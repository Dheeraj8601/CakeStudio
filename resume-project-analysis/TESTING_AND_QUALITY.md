# Testing and quality

## Repository evidence

The test project is `backend/CakeStudio.Tests` and references xUnit, Moq and FluentAssertions. One checked-in test source file, `Unit/Application/Services/AuthServiceTests.cs`, contains seven `[Fact]` methods covering successful/duplicate registration, valid/invalid login, and refresh token success/invalid/expired cases.

The tests use mocked dependencies and assert outcomes and selected interactions. They are unit-style service tests, not integration tests. No API integration, browser E2E, frontend test framework, test report, coverage report, or CI validation is present. Playwright is used by invoice PDF generation; its dependency does not establish E2E tests.

## Metrics

| Metric | Value | Evidence and confidence |
|---|---:|---|
| Test source files | 1 | `rg --files backend/CakeStudio.Tests -g '*.cs'`; High |
| xUnit facts | 7 | Count `[Fact]` in source; High |
| Theories | 0 | Count `[Theory]` in source; High |
| Passed / failed | NOT MEASURED | No test run result retained; High confidence repo lacks a report |
| Coverage | NOT MEASURED | No coverage artifact; High |
| API endpoints covered | NOT MEASURED | Tests target AuthService only; no API test project; High |
| CI/build status | NOT MEASURED | No workflows under `.github/workflows`; no clean build performed; High |

## Quality gates

No committed GitHub Actions workflow or other CI file was found. `package.json` defines `npm run lint` and `npm run build`, but their status is not verified because this audit did not run tests, builds, or lint. Existing local bin/obj content is modified and cannot serve as clean build evidence.

## Recommendations

Add unit tests for payment transitions, webhook duplicate handling, order authorization, inventory changes, and refresh-token rotation; add API integration tests for cookie/CSRF/auth boundaries; add frontend tests for guest/customer checkout and auth states. Capture test command, SDK/runtime versions, pass/fail output and coverage report as CI artifacts. Do not put a coverage percentage on a resume until a generated report supports it.
