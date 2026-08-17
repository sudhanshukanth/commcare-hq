# Single-Form Merge API Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add an API endpoint that overwrites a single form's JSON within an existing app, without touching any other form, module, or app-level field.

**Architecture:** A new `_merge_form_into_app(existing_app_json, module_unique_id, form_unique_id, form_source, extra_properties=None)` helper lives next to `_merge_source_into_app` in `corehq/apps/app_manager/models/applications.py`. It locates the target module by `unique_id`, then the target form within that module's `forms` list by `unique_id`, and replaces only that form's dict — everything else in the app JSON is returned unchanged. Form XML is not part of that dict — it lives as a couch attachment on the app doc named `"<form_unique_id>.xml"`, exposed via the `Form.source` descriptor (`corehq/apps/app_manager/models/forms.py:74-112`) — so the request body may include a reserved `_source_xml` key (a raw XML string) alongside the form's JSON fields; `overwrite_form_from_source` pops it before merging and, if present, assigns it to `app.get_form(form_id).source` after `wrap_app`, which updates the attachment and re-derives `xmlns`. If `_source_xml` is absent, the existing form XML is left untouched, matching the overlay semantics `_merge_source_into_app` already uses for app-level fields. A new `overwrite_form_from_source(domain, app_id, module_id, form_id, source, extra_properties=None)` wraps `_merge_form_into_app` the same way `overwrite_app_from_source` wraps `_merge_source_into_app` (load doc, merge, `wrap_app`, apply XML if given, save). A new view `merge_form_api` in `corehq/apps/app_manager/views/app_import_api.py` exposes it at `PUT /a/<domain>/apps/api/<app_id>/modules/<module_id>/forms/<form_id>/`, following the exact decorator stack and JSON-error-response conventions already used by `import_app_api`.

**Tech Stack:** Django views, Couch app docs (`get_app_doc`/`wrap_app`), pytest + Django `TestCase`.

## Global Constraints

- Follow the existing `app_import_api.py` decorator stack exactly: `@waf_allow('XSS_BODY')`, `@csrf_exempt`, `@json_error`, `@require_permission(HqPermissions.edit_apps, login_decorator=api_auth())`, `@api_throttle`.
- Error responses use `JsonResponse({'success': False, 'error': ...}, status=...)` — never raise raw exceptions to the client.
- `_merge_form_into_app` must not recurse into nested JSON beyond locating module/form by `unique_id` — whole-form replace, matching the existing shallow-merge style of `_merge_source_into_app`.
- New model with a `domain` field is NOT introduced by this change — no dump/deletion registration needed.
- Tests must cover: happy path, module not found, form not found, mismatched `doc_type`/app id (if applicable), the `_source_xml` present/absent cases, and the view-level auth/permission/404 cases, matching the patterns in `test_app_update_from_source.py` and the `import_app_api` tests in `test_views.py`.
- `_source_xml` is a reserved top-level key in the request body, not a real `Form` JSON field — pop it before handing the remaining dict to `_merge_form_into_app` so it never ends up stored as a form property.

---

### Task 1: `_merge_form_into_app` helper + unit tests

**Files:**
- Modify: `corehq/apps/app_manager/models/applications.py` (add function near `_merge_source_into_app`, i.e. after line 2063)
- Test: `corehq/apps/app_manager/tests/test_app_update_from_source.py`

**Interfaces:**
- Produces: `_merge_form_into_app(existing_app_json: dict, module_unique_id: str, form_unique_id: str, form_source: dict, extra_properties: dict | None = None) -> dict`
  - Returns a new app JSON dict (does not mutate `existing_app_json`).
  - Raises `AppEditingError` if no module with `unique_id == module_unique_id` exists, or no form with `unique_id == form_unique_id` exists inside that module's `forms` list.
  - The returned form dict always has `unique_id` forced to `form_unique_id`, regardless of what `form_source` contains.

- [ ] **Step 1: Write the failing tests**

```python
# in corehq/apps/app_manager/tests/test_app_update_from_source.py

from corehq.apps.app_manager.models.applications import (
    _merge_form_into_app,
    _merge_source_into_app,
    overwrite_app_from_source,
)


def _existing_with_modules():
    return {
        'doc_type': 'Application',
        '_id': 'existing-id',
        '_rev': '3-abc',
        'domain': 'target-domain',
        'version': 7,
        'name': 'Existing App',
        'modules': [
            {
                'unique_id': 'module-1',
                'name': {'en': 'Module One'},
                'forms': [
                    {'unique_id': 'form-1', 'name': {'en': 'Old Form'}, 'xmlns': 'old-xmlns'},
                    {'unique_id': 'form-2', 'name': {'en': 'Other Form'}, 'xmlns': 'other-xmlns'},
                ],
            },
            {
                'unique_id': 'module-2',
                'name': {'en': 'Module Two'},
                'forms': [
                    {'unique_id': 'form-3', 'name': {'en': 'Third Form'}, 'xmlns': 'third-xmlns'},
                ],
            },
        ],
    }


class MergeFormIntoAppTests(SimpleTestCase):
    def test_replaces_only_target_form(self):
        existing = _existing_with_modules()
        new_form = {'name': {'en': 'New Form'}, 'xmlns': 'new-xmlns'}

        merged = _merge_form_into_app(existing, 'module-1', 'form-1', new_form)

        target_module = next(m for m in merged['modules'] if m['unique_id'] == 'module-1')
        target_form = next(f for f in target_module['forms'] if f['unique_id'] == 'form-1')
        assert target_form == {'unique_id': 'form-1', 'name': {'en': 'New Form'}, 'xmlns': 'new-xmlns'}

        untouched_form = next(f for f in target_module['forms'] if f['unique_id'] == 'form-2')
        assert untouched_form == {'unique_id': 'form-2', 'name': {'en': 'Other Form'}, 'xmlns': 'other-xmlns'}

        other_module = next(m for m in merged['modules'] if m['unique_id'] == 'module-2')
        assert other_module == existing['modules'][1]

    def test_does_not_mutate_existing_app_json(self):
        existing = _existing_with_modules()
        original_copy = _existing_with_modules()

        _merge_form_into_app(existing, 'module-1', 'form-1', {'name': {'en': 'New Form'}})

        assert existing == original_copy

    def test_forces_unique_id_from_url_not_source(self):
        existing = _existing_with_modules()
        new_form = {'unique_id': 'spoofed-id', 'name': {'en': 'New Form'}}

        merged = _merge_form_into_app(existing, 'module-1', 'form-1', new_form)

        target_module = next(m for m in merged['modules'] if m['unique_id'] == 'module-1')
        target_form = next(f for f in target_module['forms'] if f['unique_id'] == 'form-1')
        assert target_form['unique_id'] == 'form-1'

    def test_raises_when_module_not_found(self):
        existing = _existing_with_modules()

        with pytest.raises(AppEditingError, match='module-missing'):
            _merge_form_into_app(existing, 'module-missing', 'form-1', {})

    def test_raises_when_form_not_found_in_module(self):
        existing = _existing_with_modules()

        with pytest.raises(AppEditingError, match='form-missing'):
            _merge_form_into_app(existing, 'module-1', 'form-missing', {})

    def test_raises_when_form_belongs_to_different_module(self):
        existing = _existing_with_modules()

        # form-3 exists, but under module-2, not module-1
        with pytest.raises(AppEditingError, match='form-3'):
            _merge_form_into_app(existing, 'module-1', 'form-3', {})

    def test_extra_properties_applied_at_app_level(self):
        existing = _existing_with_modules()

        merged = _merge_form_into_app(
            existing, 'module-1', 'form-1', {'name': {'en': 'New Form'}},
            extra_properties={'version': 8},
        )

        assert merged['version'] == 8
```

Add `SimpleTestCase` and `pytest` to the file's existing imports if not already present (check top of file — `pytest` is already imported; add `from django.test import SimpleTestCase` next to the existing `from django.test import TestCase`).

- [ ] **Step 2: Run tests to verify they fail**

Run: `uv run pytest --reusedb=1 corehq/apps/app_manager/tests/test_app_update_from_source.py::MergeFormIntoAppTests -v`
Expected: FAIL with `ImportError` / `AttributeError: _merge_form_into_app` (function does not exist yet).

- [ ] **Step 3: Write minimal implementation**

Add this function to `corehq/apps/app_manager/models/applications.py` immediately after `_merge_source_into_app` (after line 2063):

```python
def _merge_form_into_app(existing_app_json, module_unique_id, form_unique_id, form_source, extra_properties=None):
    """Return a new app JSON built from ``existing_app_json`` with a single
    form's content replaced from ``form_source``.

    Locates the form by ``form_unique_id`` within the module identified by
    ``module_unique_id`` and replaces its JSON in place; all other forms,
    modules, and app-level fields are left untouched. Raises
    ``AppEditingError`` if the module or form cannot be found.
    """
    merged = dict(existing_app_json)
    modules = [dict(module) for module in merged.get('modules', [])]

    target_module = None
    for module in modules:
        if module.get('unique_id') == module_unique_id:
            target_module = module
            break
    if target_module is None:
        raise AppEditingError(
            "Module '{}' not found in app".format(module_unique_id)
        )

    forms = list(target_module.get('forms', []))
    form_index = None
    for i, form in enumerate(forms):
        if form.get('unique_id') == form_unique_id:
            form_index = i
            break
    if form_index is None:
        raise AppEditingError(
            "Form '{}' not found in module '{}'".format(form_unique_id, module_unique_id)
        )

    forms[form_index] = dict(form_source, unique_id=form_unique_id)
    target_module['forms'] = forms
    merged['modules'] = modules

    if extra_properties:
        merged.update(extra_properties)
    return merged
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `uv run pytest --reusedb=1 corehq/apps/app_manager/tests/test_app_update_from_source.py::MergeFormIntoAppTests -v`
Expected: PASS (7 tests)

- [ ] **Step 5: Commit**

```bash
git add corehq/apps/app_manager/models/applications.py corehq/apps/app_manager/tests/test_app_update_from_source.py
git commit -m "feat: add _merge_form_into_app for single-form app updates"
```

---

### Task 2: `overwrite_form_from_source` + integration tests

**Files:**
- Modify: `corehq/apps/app_manager/models/applications.py` (add function after `overwrite_app_from_source`, i.e. after line 2099)
- Test: `corehq/apps/app_manager/tests/test_app_update_from_source.py`

**Interfaces:**
- Consumes: `_merge_form_into_app` from Task 1 (exact signature above); `get_app_doc(domain, app_id)`, `wrap_app(doc)` (both already imported in `applications.py`); `AppEditingError` (already imported).
- Produces: `overwrite_form_from_source(domain: str, app_id: str, module_id: str, form_id: str, source: dict, extra_properties: dict | None = None) -> Application`
  - `source` may contain a reserved `_source_xml: str` key. It is popped out before the remaining dict is passed to `_merge_form_into_app`, then — if present — assigned to `app.get_form(form_id).source` after `wrap_app`, which updates the form's XML attachment (`"<form_id>.xml"`) and re-derives `xmlns` (see `FormSource.__set__`, `corehq/apps/app_manager/models/forms.py:101-112`). If absent, the form's existing XML attachment is left untouched.
  - Raises `ResourceNotFound` if `app_id` does not exist in `domain` (propagated from `get_app_doc`).
  - Raises `AppEditingError` if the module/form is not found (propagated from `_merge_form_into_app`).
  - Saves the app via `app.save()` and returns the saved `Application` instance with its version bumped.
  - Unlike `overwrite_app_from_source`, does NOT touch the app-level `_attachments` dict, report-config remapping, or media valid-domains — the only attachment this endpoint ever writes is the target form's own XML, via the `Form.source` setter, not `save_attachments`.

- [ ] **Step 1: Write the failing tests**

```python
# in corehq/apps/app_manager/tests/test_app_update_from_source.py

class OverwriteFormFromSourceTests(TestCase):
    def setUp(self):
        self.domain = create_domain('form-merge-domain')
        self.addCleanup(self.domain.delete)

        self.app = Application.new_app(self.domain.name, 'Test App')
        module = self.app.add_module(Module.new_module('Module One', lang='en'))
        form = module.new_form('Form One', lang='en', attachment='<xml/>')
        self.module_id = module.unique_id
        self.form_id = form.unique_id
        self.app.save()

    def test_overwrites_only_target_form(self):
        new_source = {'name': {'en': 'Updated Form Name'}}

        updated_app = overwrite_form_from_source(
            self.domain.name, self.app._id, self.module_id, self.form_id, new_source
        )

        form = updated_app.get_module_by_unique_id(self.module_id).get_form_by_unique_id(self.form_id)
        assert form.name['en'] == 'Updated Form Name'
        assert updated_app.version > self.app.version

    def test_raises_resource_not_found_for_missing_app(self):
        with pytest.raises(ResourceNotFound):
            overwrite_form_from_source(
                self.domain.name, 'missing-app-id', self.module_id, self.form_id, {}
            )

    def test_raises_app_editing_error_for_missing_module(self):
        with pytest.raises(AppEditingError):
            overwrite_form_from_source(
                self.domain.name, self.app._id, 'missing-module', self.form_id, {}
            )

    def test_raises_app_editing_error_for_missing_form(self):
        with pytest.raises(AppEditingError):
            overwrite_form_from_source(
                self.domain.name, self.app._id, self.module_id, 'missing-form', {}
            )

    def test_extra_properties_are_applied(self):
        updated_app = overwrite_form_from_source(
            self.domain.name, self.app._id, self.module_id, self.form_id,
            {'name': {'en': 'Updated Form Name'}},
            extra_properties={'comment': 'merged via api'},
        )

        assert updated_app.comment == 'merged via api'

    def test_updates_form_xml_when_source_xml_provided(self):
        # use get_blank_form_xml so the XML is valid enough for wrapped_xform()
        # to parse without error (FormSource.__set__ derives xmlns from it)
        from corehq.apps.app_manager.views.utils import get_blank_form_xml
        new_xml = get_blank_form_xml('Updated Form Name')

        updated_app = overwrite_form_from_source(
            self.domain.name, self.app._id, self.module_id, self.form_id,
            {'name': {'en': 'Updated Form Name'}, '_source_xml': new_xml},
        )

        form = updated_app.get_module_by_unique_id(self.module_id).get_form_by_unique_id(self.form_id)
        assert form.source == new_xml

    def test_leaves_form_xml_unchanged_when_source_xml_absent(self):
        form_before = self.app.get_module_by_unique_id(self.module_id).get_form_by_unique_id(self.form_id)
        original_source = form_before.source

        updated_app = overwrite_form_from_source(
            self.domain.name, self.app._id, self.module_id, self.form_id,
            {'name': {'en': 'Updated Form Name'}},
        )

        form_after = updated_app.get_module_by_unique_id(self.module_id).get_form_by_unique_id(self.form_id)
        assert form_after.source == original_source

    def test_source_xml_not_stored_as_form_json_field(self):
        updated_app = overwrite_form_from_source(
            self.domain.name, self.app._id, self.module_id, self.form_id,
            {'name': {'en': 'Updated Form Name'}, '_source_xml': '<h:html/>'},
        )

        form = updated_app.get_module_by_unique_id(self.module_id).get_form_by_unique_id(self.form_id)
        assert not hasattr(form, '_source_xml')
        assert '_source_xml' not in form.to_json()
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `uv run pytest --reusedb=1 corehq/apps/app_manager/tests/test_app_update_from_source.py::OverwriteFormFromSourceTests -v`
Expected: FAIL with `ImportError` / `NameError: overwrite_form_from_source`.

- [ ] **Step 3: Write minimal implementation**

Add this function to `corehq/apps/app_manager/models/applications.py` immediately after `overwrite_app_from_source` (after line 2099):

```python
def overwrite_form_from_source(domain, app_id, module_id, form_id, source, extra_properties=None):
    """Update a single form within the app ``app_id`` in ``domain`` in place
    from an uploaded JSON ``source``, leaving all other forms, modules, and
    app-level fields untouched.

    ``source`` may include a reserved ``_source_xml`` key containing the
    form's new XForm XML; if present it is applied via the ``Form.source``
    setter (which updates the form's XML attachment) rather than being
    merged into the form's JSON. If absent, the form's existing XML is left
    untouched.

    Raises ``ResourceNotFound`` if the app does not exist in ``domain`` and
    ``AppEditingError`` if the module or form cannot be found.
    """
    source = dict(source)
    source_xml = source.pop('_source_xml', None)

    app_doc = get_app_doc(domain, app_id)
    merged = _merge_form_into_app(app_doc, module_id, form_id, source, extra_properties)
    app = wrap_app(merged)

    if source_xml is not None:
        app.get_form(form_id).source = source_xml

    app.save()
    return app
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `uv run pytest --reusedb=1 corehq/apps/app_manager/tests/test_app_update_from_source.py::OverwriteFormFromSourceTests -v`
Expected: PASS (8 tests)

- [ ] **Step 5: Commit**

```bash
git add corehq/apps/app_manager/models/applications.py corehq/apps/app_manager/tests/test_app_update_from_source.py
git commit -m "feat: add overwrite_form_from_source for single-form app updates"
```

---

### Task 3: `merge_form_api` view + URL wiring + view tests

**Files:**
- Modify: `corehq/apps/app_manager/views/app_import_api.py` (add view + handler after `multimedia_status_api`, i.e. after line 163)
- Modify: `corehq/apps/app_manager/urls.py` (import + url pattern, near lines 89-91 and 263-266)
- Test: `corehq/apps/app_manager/tests/test_views.py`

**Interfaces:**
- Consumes: `overwrite_form_from_source(domain, app_id, module_id, form_id, source, extra_properties=None)` from Task 2 (exact signature above); existing imports already in `app_import_api.py` (`json`, `ResourceNotFound`, `JsonResponse`, `csrf_exempt`, `require_GET`/`require_POST`, `api_throttle`, `AppEditingError`, `api_auth`, `waf_allow`, `require_permission`, `HqPermissions`, `json_error`).
- Produces: URL name `merge_form_api`, view function `merge_form_api(request, domain, app_id, module_id, form_id)`.

- [ ] **Step 1: Write the failing tests**

```python
# in corehq/apps/app_manager/tests/test_views.py
# (place near existing import_app_api tests; adjust imports/fixtures to match
# whatever base class/fixture those neighboring tests already use for an
# authenticated domain + app_id, e.g. reuse their setUp/domain/app fixtures)

import json

from django.test import Client
from django.urls import reverse


class MergeFormApiTests(TestCase):
    def setUp(self):
        self.domain = create_domain('form-merge-view-domain')
        self.addCleanup(self.domain.delete)

        self.app = Application.new_app(self.domain.name, 'Test App')
        module = self.app.add_module(Module.new_module('Module One', lang='en'))
        form = module.new_form('Form One', lang='en', attachment='<xml/>')
        self.module_id = module.unique_id
        self.form_id = form.unique_id
        self.app.save()

        self.client = Client()
        # reuse whichever login/api-key helper the existing import_app_api
        # tests in this file use to authenticate requests, e.g.:
        # self.client.login(username=self.user.username, password='password')

    def _url(self, app_id=None, module_id=None, form_id=None):
        return reverse('merge_form_api', kwargs={
            'domain': self.domain.name,
            'app_id': app_id or self.app._id,
            'module_id': module_id or self.module_id,
            'form_id': form_id or self.form_id,
        })

    def test_merges_form_and_returns_success(self):
        payload = {'name': {'en': 'Updated Via API'}}

        response = self.client.put(
            self._url(), data=json.dumps(payload), content_type='application/json'
        )

        assert response.status_code == 200
        body = response.json()
        assert body['success'] is True
        assert 'version' in body

    def test_returns_404_for_missing_app(self):
        response = self.client.put(
            self._url(app_id='missing-app'), data=json.dumps({}), content_type='application/json'
        )

        assert response.status_code == 404
        assert response.json()['success'] is False

    def test_returns_400_for_missing_module(self):
        response = self.client.put(
            self._url(module_id='missing-module'), data=json.dumps({}), content_type='application/json'
        )

        assert response.status_code == 400
        assert response.json()['success'] is False

    def test_returns_400_for_invalid_json_body(self):
        response = self.client.put(
            self._url(), data='not json', content_type='application/json'
        )

        assert response.status_code == 400
        assert response.json()['success'] is False

    def test_rejects_get_method(self):
        response = self.client.get(self._url())

        assert response.status_code == 405

    def test_merges_form_xml_when_source_xml_provided(self):
        from corehq.apps.app_manager.views.utils import get_blank_form_xml
        new_xml = get_blank_form_xml('Updated Via API')
        payload = {'name': {'en': 'Updated Via API'}, '_source_xml': new_xml}

        response = self.client.put(
            self._url(), data=json.dumps(payload), content_type='application/json'
        )

        assert response.status_code == 200
        app = Application.get(self.app._id)
        form = app.get_module_by_unique_id(self.module_id).get_form_by_unique_id(self.form_id)
        assert form.source == new_xml
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `uv run pytest --reusedb=1 corehq/apps/app_manager/tests/test_views.py::MergeFormApiTests -v`
Expected: FAIL with `NoReverseMatch: Reverse for 'merge_form_api' not found`.

- [ ] **Step 3: Write minimal implementation**

Add to `corehq/apps/app_manager/views/app_import_api.py` after `multimedia_status_api`/`_handle_multimedia_status` (after line 163):

```python
from django.views.decorators.http import require_http_methods

from corehq.apps.app_manager.models import overwrite_form_from_source


@waf_allow('XSS_BODY')
@csrf_exempt
@json_error
@require_permission(HqPermissions.edit_apps, login_decorator=api_auth())
@api_throttle
@require_http_methods(['PUT'])
def merge_form_api(request, domain, app_id, module_id, form_id):
    return _handle_merge_form(request, domain, app_id, module_id, form_id)


def _handle_merge_form(request, domain, app_id, module_id, form_id):
    try:
        source = json.loads(request.body)
    except (json.JSONDecodeError, UnicodeDecodeError):
        return JsonResponse({'success': False, 'error': 'Invalid JSON body'}, status=400)

    try:
        app = overwrite_form_from_source(domain, app_id, module_id, form_id, source)
    except ResourceNotFound:
        return JsonResponse({'success': False, 'error': 'Application not found'}, status=404)
    except AppEditingError as e:
        return JsonResponse({'success': False, 'error': str(e)}, status=400)

    return JsonResponse({'success': True, 'app_id': app._id, 'version': app.version}, status=200)
```

Move the `from corehq.apps.app_manager.models import overwrite_form_from_source` and `from django.views.decorators.http import require_http_methods` imports up to the top of the file, next to the existing `from django.views.decorators.http import require_GET, require_POST` line (combine into one import) and next to `from corehq.apps.app_manager.models import overwrite_app_from_source`.

In `corehq/apps/app_manager/urls.py`:
1. Add `merge_form_api` to the existing import block near line 89-91:
```python
    import_app_api,
    merge_form_api,
    multimedia_status_api,
    upload_multimedia_api,
```
2. Add a URL pattern near line 263-266:
```python
    url(r'^api/(?P<app_id>[\w-]+)/modules/(?P<module_id>[\w-]+)/forms/(?P<form_id>[\w-]+)/$',
        merge_form_api, name='merge_form_api'),
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `uv run pytest --reusedb=1 corehq/apps/app_manager/tests/test_views.py::MergeFormApiTests -v`
Expected: PASS (6 tests)

- [ ] **Step 5: Commit**

```bash
git add corehq/apps/app_manager/views/app_import_api.py corehq/apps/app_manager/urls.py corehq/apps/app_manager/tests/test_views.py
git commit -m "feat: add merge_form_api endpoint for single-form app updates"
```

---

### Task 4: API documentation

**Files:**
- Modify: whichever file documents `import_app_api` (the PR that introduced it added docs per its description — locate via `grep -rl "import_app_api\|api/import_app" corehq/apps/app_manager/ --include=*.md`, or check `corehq/apps/app_manager/static/app_manager` API docs directory if the import-app docs live outside `app_manager` in a top-level `docs/` API reference).

**Interfaces:**
- Consumes: nothing new — pure documentation.
- Produces: nothing consumed by later tasks — this is the final task.

- [ ] **Step 1: Locate the existing import_app_api documentation**

Run: `grep -rl "import_app_api\|api/import_app" --include=*.md --include=*.rst .`

Read whatever file(s) that finds to match its existing structure and tone exactly (request method, path, auth, request body, response body, status codes, example).

- [ ] **Step 2: Add a matching section for the new endpoint**

Document, following the same structure as the `import_app_api` section found in Step 1:
- `PUT /a/<domain>/apps/api/<app_id>/modules/<module_id>/forms/<form_id>/`
- Auth: same as `import_app_api` (API key / digest via `api_auth()`, requires `edit_apps` permission)
- Request body: raw JSON object representing the new form content (same shape as a form entry inside an app's `modules[i].forms[j]`, minus `unique_id` which is taken from the URL), plus an optional reserved `_source_xml` key (string) containing the form's new XForm XML. If `_source_xml` is omitted, the form's existing XML is left unchanged.
- Success response: `{"success": true, "app_id": "...", "version": <int>}`, status 200
- Error responses: `{"success": false, "error": "..."}` with status 404 (app not found) or 400 (module/form not found, invalid JSON)

- [ ] **Step 3: Commit**

```bash
git add <doc file(s) modified in Step 2>
git commit -m "docs: document single-form update API endpoint"
```
