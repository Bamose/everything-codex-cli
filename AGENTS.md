# Codex Project Rules

These rules apply to all work in this repository.

## Security (mandatory)
- Never hardcode secrets, tokens, or credentials.
- Validate all user input; use schema validation where possible.
- Use parameterized queries; never string-concatenate SQL.
- Sanitize output and guard against XSS/CSRF where applicable.
- Ensure auth and authorization checks on every protected route.
- Do not leak sensitive data in error messages or logs.

## Testing (mandatory)
- Follow TDD: write failing tests first, then implement, then refactor.
- Maintain >=80% coverage (unit + integration + E2E for critical flows).
- Add tests for edge cases and error paths, not just happy paths.
- Do not change tests to "make them pass" unless the tests are wrong.

## Code Quality
- Prefer immutability; avoid in-place mutation of objects/arrays.
- Keep functions small (<50 lines) and files focused (<800 lines).
- Avoid deep nesting (>4 levels) by extracting helpers.
- Handle errors explicitly; no silent failures.
- Avoid console.log in committed code.
- Avoid hardcoded values; use constants or configuration.

## Patterns
- API responses should follow a consistent shape:
  - success: boolean
  - data?: payload
  - error?: string
  - meta?: { total, page, limit }
- Prefer repository/service layers for data access and business logic.
- Use custom hooks for reusable UI logic when applicable.

## Workflow
- For complex changes, create a clear implementation plan before coding.
- After significant code changes, perform a review pass for security,
  correctness, and maintainability before finishing.
- Keep diffs minimal and targeted; avoid broad refactors unless requested.
- Commit messages follow: `<type>: <description>` where type is one of
  feat, fix, refactor, docs, test, chore, perf, ci.
