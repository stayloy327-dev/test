# Artifact Review Checklist 🔍

> **AGENTS:** Do not mark a feature or task as "Complete" until you verify these checks manually or via automated test runs. Provide terminal logs or mobile/browser verification results as proof.  
> **HUMANS:** Use this checklist before accepting Agent-generated code.

## Code Quality & Safety
- [ ] No `any` types used, unless strictly justified with `unknown` and type guards.
- [ ] Protected files/directories were NOT modified without permission.
- [ ] No unrelated files, tests, or assets were deleted.
- [ ] Screen code is not overloaded with business logic.
- [ ] AI output is validated before UI rendering.

## Execution & Testing
- [ ] App boots without fatal Expo errors.
- [ ] Linter passes (`npm run lint` or equivalent).
- [ ] Type check passes.
- [ ] Related unit tests pass for touched helpers/validators.
- [ ] UI was tested on a mobile-sized viewport or real device.
- [ ] At least one end-to-end manual run of the affected feature was completed.

## UX & Product Scope
- [ ] The change supports a PRD-approved feature.
- [ ] The copy remains warm, clear, and suitable for Chinese mobile users.
- [ ] The UI is mobile-first and avoids cramped OTA-style layouts.
- [ ] No V2-only features were silently introduced.

## Artifact Handoff
- [ ] `MEMORY.md` was updated with any architectural decisions or newly discovered quirks.
- [ ] Any new commands or conventions were reflected in `agent_docs/`.
- [ ] If a blocker remains, it is documented clearly for the next session.
