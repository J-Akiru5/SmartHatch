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

## Decisions still open

- Exact first-increment scope for Kath's brooder UI (farmer-facing full interface vs one screen vs local hardware console first).
- How "farm owner only" interacts with the existing `operations` admin scope in D44.
- Any physical verification results from the checklist remain outstanding.
