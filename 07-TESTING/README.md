# Testing strategy

Use a test pyramid appropriate to the project.

- Unit tests: pure logic and edge cases.
- Integration tests: database, API, auth, and service boundaries.
- End-to-end tests: critical user journeys in a real browser/device environment.
- Visual tests: layout regressions for key screens where useful.
- Accessibility tests: automated checks plus keyboard/manual review.
- Regression tests: every fixed defect should have a reproducible test when practical.

A passing test suite does not prove the absence of defects. Report scope and limitations.
