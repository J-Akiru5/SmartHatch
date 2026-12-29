# Owner Decisions — Follow-up to GPT's Four Questions

- **Date:** 2026-12-29
- **Owner:** Master Jeff
- **Context:** Answers to the four decisions GPT flagged in `GPT_RESPONSE_2026-12-29.md`
- **Status:** Recorded by the orchestrator; no implementation or physical verification performed.

## Decisions

| # | GPT question | Master Jeff's answer | Planning implication |
| --- | --- | --- | --- |
| 1 | Should brooder monitoring/control be visible in the farmer-facing Flutter app, or initially only in the local hardware console? | "There is none and I tasked kath to build it." | No brooder UI exists today; Kath has been tasked to build the brooder interface. Working interpretation: farmer-facing Flutter app, with local console as diagnostics only. Confirm with Kath if the first build is limited to a specific screen or local console. This supersedes the earlier incubator-only UI scope for future implementation; the existing `incubator_only_ui_test.dart` constraint will need review when the brooder UI work starts. |
| 2 | Does a physical brooder chamber and dedicated brooder fan exist? | "yes they all exists" | Owner reports that the physical brooder chamber and dedicated brooder fan exist, along with the listed hardware. This is owner-reported context, not physical verification. Identity, pin mapping, electrical ratings, polarity, wiring, airflow, and operational behavior still require checklist evidence. Brooder fan support must wait for confirmed physical mapping. |
| 3 | Who is authorized to sign off that independent over-temperature protection and heater-connected physical tests are adequate? | "Mary Charlyn Aguirre" | Mary Charlyn Aguirre is the named owner-designated sign-off authority for independent over-temperature protection and heater-connected physical verification. This records the authority; it does not claim her sign-off has occurred. The physical checklist and Phase 2 safety gates should require her approval before heater-connected operation. |
| 4 | Who can change desired incubator/brooder settings and initiate or stop a batch or brooder lifecycle? | "Farm owner only" | Only the farm owner role may change desired incubator/brooder settings and initiate/stop batch or brooder lifecycle. This conflicts with the current D44 `operations` admin override authority and the existing owner/monitor/admin model; Phase 2 must reconcile the authorization design. No permissions or code were changed now. |

## Follow-up implications for Phase 2

- **Brooder scope:** Brooder is now explicitly in scope for the frontend build (Kath) and must be defined in the shared contract. The earlier K06 exclusion of brooder from farmer-facing UI is superseded for planning, but the exact first increment and app exposure should be coordinated with Kath.
- **Hardware inventory:** Add owner-reported existence of brooder chamber and dedicated brooder fan to the checklist context. Do not mark fan mapping, ratings, or operation as verified until physically inspected.
- **Safety authority:** Name Mary Charlyn Aguirre in the safety/acceptance gate and checklist sign-off fields; physical testing remains **NOT STARTED**.
- **Authorization model:** Treat `farm owner only` as the product rule. Phase 2 backend/frontend contract must define how this maps to existing owner/operations-admin powers and whether D44 admin override functions need restriction or an explicit exception.

## Follow-up clarifications (answered 2026-12-29)

| # | GPT follow-up question | Master Jeff's answer | Planning implication |
| --- | --- | --- | --- |
| 1 | Should Kath integrate brooder as a chamber section within Active Incubation or as a separate Brooder page? | "Let Kath handle the UI, she knows what to do." | UI layout, placement, and interaction design are delegated to Kath. Phase 2 should document contract, state, safety, and authorization constraints without prescribing layout. |
| 2 | Does the existing owner role represent the farm owner, or the platform owner? | "It is the owner." Followed by Kath's RBAC summary. | The per-batch `owner` role is the farm owner and holds operational authority for their own batch. No global admin role exists; `incubator_admin_users` catalog/operations scopes are planned and not live; D44 operations-admin override conflicts with "farm owner only" and must be reconciled in Phase 2. See `RBAC_REFERENCE_2026-12-29.md`. |
| 3 | Should Mary's sign-off be recorded directly in the physical checklist with date, evidence reference, and approval status? | "Yes" | Add named approval fields for Mary Charlyn Aguirre to the physical checklist sign-off section. This does not claim her sign-off has occurred. |

## Remaining open items

- Physical verification results from the checklist remain outstanding (checklist overall status: NOT STARTED).
- Reconcile the planned D44 `operations` admin override with the owner-only operational policy in Phase 2 contracts/authorization design.
- Confirm/test hosted TEST migration and deployment state when separately authorized; production MAIN remains untouched.
