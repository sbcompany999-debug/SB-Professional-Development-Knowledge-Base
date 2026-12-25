# Universal Development Standard

## 1. Discover
- Inspect repository, instructions, package manifests, environment, git status, and deployment configuration.
- Identify user roles, critical journeys, constraints, integrations, data sensitivity, and failure modes.
- Ask one focused clarification only when a missing decision blocks safe progress.

## 2. Plan
- Define acceptance criteria before implementation.
- Select the simplest suitable architecture and stack.
- Identify data model, API boundaries, permissions, and migration needs.
- Plan responsive behavior, accessibility, observability, and recovery.

## 3. Design
- Establish design tokens: color, typography, spacing, radii, shadows, motion.
- Define hierarchy, navigation, component states, and responsive breakpoints.
- Avoid generic template appearance; make design choices fit the product and audience.
- Respect reduced-motion preferences and contrast requirements.
- Use licensed assets and document their source.

## 4. Implement
- Follow existing project conventions.
- Use typed interfaces where supported.
- Keep components focused and reusable without over-abstraction.
- Validate inputs on the server and enforce authorization server-side.
- Provide loading, empty, error, success, and disabled states.
- Avoid placeholder controls presented as finished functionality.

## 5. Verify
- Run formatting, lint, typecheck, unit, integration, build, and relevant E2E tests.
- Test critical flows and failure cases.
- Check keyboard navigation, semantic structure, labels, focus, and contrast.
- Test representative small and large viewports.
- Review dependency and security risks.
- Measure performance instead of guessing.

## 6. Deliver
- Summarize changes and trade-offs.
- List commands actually executed and outcomes.
- Distinguish automated checks from manual checks.
- List known limitations and deployment steps.
- Never claim production readiness based only on a successful build.
