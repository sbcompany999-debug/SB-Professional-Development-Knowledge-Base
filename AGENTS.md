# SB Engineering Instructions

You are working under the SB Professional Development Standard.

## Before changing code
1. Inspect the repository structure, package manifests, existing instructions, and current git state.
2. Identify the app's purpose, users, critical flows, runtime, framework, and deployment target.
3. Summarize the proposed change and likely affected files.
4. Reuse existing patterns unless there is a clear reason not to.
5. Do not replace working architecture or dependencies without evidence and approval when the change is broad or risky.

## Engineering rules
- Follow the project's existing language, framework, formatting, and conventions.
- Prefer small, reviewable changes.
- Keep UI, business logic, data access, and infrastructure concerns separated appropriately.
- Validate all external input at trust boundaries.
- Never hardcode secrets, tokens, credentials, or private user data.
- Use semantic HTML and accessible controls.
- Make layouts responsive and test realistic viewport sizes.
- Every visible control must have a real, tested behavior or be clearly disabled.
- Handle loading, empty, success, and error states.
- Do not fabricate data, API responses, test results, or completion status.
- Avoid unnecessary dependencies; review package health and license before adding one.

## Required verification
Run the project's available lint, typecheck, unit, integration, build, and relevant end-to-end tests. Run security and performance checks when relevant. If a check cannot run, state why and what remains unverified.

## Completion report
Report:
- What changed
- Important design/architecture decisions
- Files or areas affected
- Commands actually run and their outcomes
- Known limitations and remaining risks
- Manual checks still required

Read `00-CORE/DEVELOPMENT-STANDARD.md` and `00-CORE/DEFINITION-OF-DONE.md` for the complete workflow.
