---
name: web-ui-autotest-generator
description: Generate maintainable Web UI automation tests from frontend and backend source code. Use when asked to analyze web pages, routes, components, APIs, user flows, generate Playwright UI tests, run them, create reports, and self-check whether page features and cross-page logic are covered by standalone test assets.
---

# Web UI Autotest Generator

Use this skill to turn a Web project into an executable UI automation test suite.

The goal is not to write a few brittle scripts. The goal is to analyze frontend pages, backend APIs, user flows, and UI states, then generate maintainable Playwright tests, coverage manifests, execution commands, and reports that can run later without the generator.

## Default Stack

Use Playwright with TypeScript unless the repository clearly standardizes on another UI test framework.

Default output layout:

```text
tests/e2e/
  pages/                 # Page Object models
  specs/                 # Test specs grouped by route/page
  fixtures/              # Auth state, test data, route mocks
  utils/                 # Shared helpers
  reports/               # Generated summaries when useful
playwright.config.ts
ui-test-manifest.json
ui-test-coverage.json
```

Bundled resources:

```text
scripts/generate_manifest.py       # Heuristic source scanner -> ui-test-manifest.json
scripts/audit_selectors.py         # Selector stability audit -> ui-selector-audit.json
scripts/check_coverage.py          # Manifest/spec coverage checker -> ui-test-coverage.json
scripts/analyze_failures.py        # Playwright JSON report analyzer -> ui-test-repair-plan.json
assets/templates/                  # Playwright starter templates
assets/templates/summary.zh-CN.md.template # Chinese final report template
```

## Quick Workflow

1. Inspect the project structure and test tooling.
2. Analyze frontend routes, pages, components, UI controls, state management, and API service calls.
3. Analyze backend routes/controllers/OpenAPI documents when available.
4. Build a page-feature-api-flow manifest.
5. Audit selector stability and record test id recommendations.
6. Generate Playwright Page Objects, fixtures, specs, and CI scripts.
7. Run the tests locally when possible.
8. Analyze failures and repair generated tests when needed.
9. Self-check generated tests against the coverage rubric and score output.
10. Produce a concise report with pass/fail results, coverage gaps, selector health, and next actions.

For the detailed coverage rubric, read `references/coverage-rubric.md` only when generating or reviewing tests.

For required output schemas, read `references/output-contract.md` only when writing manifests or reports.

## Scripted First Pass

Use the bundled scripts for a deterministic baseline before relying on free-form reasoning.

Generate the initial manifest:

```bash
python3 path/to/web-ui-autotest-generator/scripts/generate_manifest.py --root . --out ui-test-manifest.json --pretty
```

Audit selector stability:

```bash
python3 path/to/web-ui-autotest-generator/scripts/audit_selectors.py --root . --out ui-selector-audit.json --pretty
```

After specs are generated, check coverage:

```bash
python3 path/to/web-ui-autotest-generator/scripts/check_coverage.py --root . --manifest ui-test-manifest.json --selector-audit ui-selector-audit.json --tests-dir tests/e2e --out ui-test-coverage.json --pretty
```

If Playwright execution fails and a JSON report exists, generate a repair plan:

```bash
python3 path/to/web-ui-autotest-generator/scripts/analyze_failures.py --report tests/e2e/reports/results.json --out ui-test-repair-plan.json --pretty
```

Treat script output as a draft:

- Fix incorrect route/page mappings before generating many tests.
- Add missing business names, permissions, and API mappings when source code is too dynamic for heuristics.
- Use `ui-selector-audit.json` to prefer stable locators and recommend `data-testid` additions.
- Keep reasons for exclusions in `ui-test-coverage.json` instead of silently dropping coverage gaps.

## Discovery Rules

Start with fast local inspection:

```bash
rg --files
```

Then identify:

- Package manager: `package.json`, lockfiles, workspace files.
- Frontend framework: React, Next.js, Vue, Nuxt, Angular, Svelte, Vite, Umi, qiankun, micro-frontends.
- Route definitions: router files, app/page conventions, route config, menu config.
- Page roots: `src/pages`, `src/views`, `app`, `pages`, `routes`.
- Reusable UI components: modals, drawers, tables, forms, uploaders, selectors, tabs, steppers.
- API layer: `src/api`, `src/services`, request clients, generated clients, GraphQL documents.
- State and auth: stores, contexts, cookies, local storage, guards, permission checks.
- Existing tests and conventions: naming, fixtures, test ids, mocking style, CI scripts.

Prefer the repository's existing style. If Playwright already exists, extend it. If Cypress is the established suite and the user did not require Playwright, follow Cypress instead.

## Frontend Analysis

Create a page inventory. For each page, identify:

- Route path and route params.
- Page title or business name.
- Entry permissions and auth requirements.
- Main components and child components.
- Visible controls: buttons, links, tabs, menus, filters, inputs, selects, date pickers.
- Form fields, validation rules, required fields, disabled states.
- Table/list columns, row actions, pagination, sorting, batch actions.
- Dialogs/drawers/popovers and their submit/cancel flows.
- Empty, loading, error, success, and permission-denied states.
- Navigation links and cross-page transitions.
- API calls triggered on load and by user action.

Use source code and stable selectors first. If UI elements lack stable selectors, generate tests with accessible locators such as `getByRole`, `getByLabel`, and `getByText`, and mention where `data-testid` would improve robustness.

Selector priority:

1. `data-testid` or existing test id conventions.
2. Accessible role and name.
3. Label text for fields.
4. Stable visible text.
5. Stable component attributes.
6. CSS selectors only when no safer option exists.

Run `scripts/audit_selectors.py` before generating specs. Use its recommendations to decide whether to:

- Generate tests with existing stable selectors.
- Prefer role/label/text locators when accessibility metadata is enough.
- Add a `missingStableSelectors` recommendation when a key element lacks a stable selector.
- Optionally patch the app to add `data-testid` only when the user wants testability changes in product code.

Do not silently use fragile selectors for core flows. If a fragile selector is unavoidable, document it in the final report.

## Backend/API Analysis

Use backend code or OpenAPI/Swagger/Apifox documents to enrich UI tests.

Extract:

- API method and path.
- Request params, body schema, required fields.
- Response fields and business status.
- Error codes and validation messages.
- Auth behavior and role requirements.
- Data lifecycle constraints, such as create -> list -> detail -> update -> delete.

Map APIs back to UI behavior:

```text
page load -> list/detail API
search/filter -> query API
create/edit form -> create/update API
delete/batch action -> mutation API
download/export -> file API
route transition -> detail or child page API
```

When backend is missing, infer contracts from the frontend API client and use route mocking where needed.

## Manifest First

Before generating many tests, create or update `ui-test-manifest.json`.

It should describe:

- Pages and routes.
- Feature inventory per page.
- UI elements and operations.
- API dependencies.
- Cross-page flows.
- Proposed test scenarios.
- Covered and missing areas.

Use the manifest as the single source of truth for generation and review. If the manifest is wrong, fix it before expanding tests.

## Test Generation Rules

Generate tests by page and user flow.

Use `assets/templates/` as the starting point when creating new Playwright files:

- `page-object.ts.template` for Page Object classes.
- `page-spec.ts.template` for page-level specs.
- `playwright.config.ts.template` when the project has no Playwright config.
- `auth-fixture.ts.template` when auth setup is needed but project-specific login is not yet known.
- `package-scripts.json.template` when adding npm scripts.
- `github-actions-e2e.yml.template` when adding GitHub Actions CI.
- `summary.zh-CN.md.template` when writing the final Chinese test report.

Every business page should usually have:

- Page loads successfully.
- Core visible controls render.
- Main list/table or primary content renders.
- Search/filter/reset flow.
- Create flow, if supported.
- Edit flow, if supported.
- Delete or destructive action flow, if supported.
- Detail/navigation flow, if supported.
- Validation errors for required form fields.
- API failure or empty-state behavior.
- Permission or unauthenticated behavior when relevant.

For cross-page flows, generate scenario specs instead of duplicating single-page checks:

```text
login -> create entity -> search entity -> open detail -> edit entity -> verify list -> delete entity
```

Avoid fragile tests:

- Do not assert implementation details that users cannot observe.
- Do not depend on arbitrary sleeps.
- Do not use order-dependent data unless the fixture creates it.
- Do not couple tests to generated CSS class names.
- Do not assume English/Chinese text if the app has i18n; inspect locale files.

Use deterministic data:

- Prefer API setup/teardown when available.
- Use unique test data names with timestamps or generated IDs.
- Keep created data isolated and cleaned up.
- If cleanup is risky, use mocked routes for destructive scenarios.

## Page Object Rules

Use Page Objects for repeated interactions and stable page semantics.

Good Page Objects expose user actions:

```ts
await userListPage.search({ name: 'Alice' })
await userListPage.createUser(data)
await userListPage.deleteUser('Alice')
```

Avoid exposing low-level selectors as the primary interface unless needed.

Page Objects should contain:

- `goto`
- core locators
- common user actions
- assertions for page-ready state
- small helpers for dialogs/tables/forms

Keep assertions in specs when they are scenario-specific. Keep reusable readiness assertions in Page Objects.

## Auth Strategy

If login is required:

1. Reuse existing auth helpers if present.
2. Prefer a Playwright `storageState` fixture.
3. If backend supports test login API, use it for setup.
4. If no stable test account exists, generate tests with a documented placeholder and mark auth setup as a required manual input.

Do not hardcode real production credentials.

## Execution

Add or reuse scripts:

```json
{
  "scripts": {
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui",
    "test:e2e:report": "playwright show-report"
  }
}
```

Run tests when feasible:

```bash
npx playwright test
```

If the app needs a dev server, start the repo's standard dev command and use Playwright `webServer` when appropriate.

If dependencies are missing and network access is unavailable, still generate the suite and clearly report that execution was not performed.

## Failure Repair Loop

When execution fails, prefer a short repair loop over leaving raw failures.

1. Run Playwright with JSON output enabled.
2. Generate `ui-test-repair-plan.json` with `scripts/analyze_failures.py`.
3. Categorize failures: selector, timeout, assertion, auth, navigation, API, test-data, or unknown.
4. Fix the highest-frequency failure class first.
5. Rerun the affected spec or the full suite.
6. Regenerate `ui-test-coverage.json`.

Repair heuristics:

- Selector failures: improve Page Object locators, add stable selector recommendations, or patch `data-testid` only when allowed.
- Timeout failures: wait for user-visible readiness, network response, or loading state disappearance.
- Assertion failures: assert stable user-visible outcomes rather than implementation details.
- Auth failures: add storage state, test login fixture, or required account documentation.
- API/data failures: add deterministic setup, route mocks, or cleanup helpers.

Stop the loop when tests pass or when a concrete blocker requires user-provided credentials, environment, or business rules.

## CI/CD Output

Make passing tests runnable without the generator.

When the project uses npm scripts, add or merge:

```json
{
  "scripts": {
    "test:e2e": "playwright test",
    "test:e2e:ci": "playwright test",
    "test:e2e:ui": "playwright test --ui",
    "test:e2e:report": "playwright show-report"
  }
}
```

When the repository uses GitHub Actions, copy and adapt `assets/templates/github-actions-e2e.yml.template` to `.github/workflows/e2e.yml`.

For other CI systems, preserve the same contract:

- install dependencies
- install Playwright browsers
- provide `E2E_BASE_URL` and auth secrets
- run `npm run test:e2e:ci`
- upload HTML/JSON/JUnit reports and traces

## Self-Review

After generation, perform a self-review before finalizing.

Run `scripts/check_coverage.py` after the first generated suite and again after fixes.

Check:

- Does every discovered route have at least one load/render test?
- Does every major button/action have a scenario or an explicit reason for exclusion?
- Does every form have required-field validation and at least one happy path?
- Are list pages tested for search/reset/pagination/empty state?
- Are destructive actions tested with confirmation and result verification?
- Are API failures or backend error states represented?
- Are important cross-page flows covered?
- Can the suite run independently after generation?
- Are selectors maintainable?
- Are test data setup and cleanup clear?

Write `ui-test-coverage.json` with covered and missing items. Missing coverage is acceptable only if it is explicitly documented with a reason.

The coverage report should include:

- overall score
- page coverage percent
- feature coverage percent
- API coverage percent
- cross-page flow coverage percent
- selector stability score when `ui-selector-audit.json` exists

## Reporting

Produce the final human-readable test report in Chinese by default. Use `assets/templates/summary.zh-CN.md.template` when writing `tests/e2e/reports/summary.md`.

Include:

- Generated files.
- Pages/routes covered.
- Number of generated tests.
- Execution command.
- Test result if executed.
- Coverage gaps.
- Overall score and score breakdown.
- Selector stability score and main selector recommendations.
- Failure repair summary if tests failed.
- Manual inputs still required, such as test accounts or environment variables.

For machine-readable reporting, output:

- Playwright HTML report.
- JUnit XML if CI needs it.
- `ui-selector-audit.json`.
- `ui-test-coverage.json`.
- `ui-test-repair-plan.json` when execution fails.
- Chinese markdown summary under `tests/e2e/reports/summary.md`.

## Completion Criteria

The task is complete only when:

- The test suite files are generated.
- The manifest, selector audit, and coverage report exist.
- Tests were executed and repaired, or a concrete blocker is reported.
- CI/local commands exist for standalone execution.
- The user can rerun passing tests independently by using a documented command.
