# GPT Follow-up — Owner Decisions and Phase 2 Confirmation

- **Captured:** 2026-12-29
- **Conversation:** "Review Brooder Actuations" (ChatGPT, authenticated session)
- **Context:** Master Jeff's answers to the four owner decisions, recorded at `OWNER_DECISIONS_2026-12-29.md` and commit `eef9dbf`
- **Note:** Formatting normalized from the ChatGPT response; substantive content preserved.

## Overall confirmation

Master Jeff's decisions resolve the four outstanding owner questions. GPT recommends proceeding with `phase-2/safety-contract-and-protocol-v1`. The overall architecture and safety direction remain unchanged, but two decisions materially affect Phase 2:

- Brooder is now officially part of the farmer-facing product.
- Operational authority belongs exclusively to the farm owner.

GPT reviewed `OWNER_DECISIONS_2026-12-29.md` and commit `eef9dbf`, including the checklist updates.

## Effect of each owner decision

| Owner decision | Assessment | Phase 2 effect |
| --- | --- | --- |
| Kath builds farmer-facing brooder UI | Accepted | Brooder becomes an explicit frontend requirement |
| Brooder chamber and fan exist | Owner-reported | Include both in architecture; physical mapping remains unverified |
| Mary Charlyn Aguirre signs off safety | Accepted | Add her approval as a mandatory physical safety gate |
| Farm owner only has operational authority | Policy constraint | Reconcile D44 permissions before implementing settings or lifecycle controls |

### 1. Brooder UI and Kath

Recommended two stages:

**Stage A — Parallel UI preparation**
- Design the farmer-facing brooder interface.
- Establish independent incubator and brooder status sections.
- Design brooder temperature, humidity, fan, heater, and humidifier presentation.
- Include explicit Start Brooder and Stop Brooder interaction designs.
- Use mock data and clearly labeled simulated states.

**Stage B — Contract-dependent integration**
- Connect UI to the approved protocol.
- Add actual lifecycle commands.
- Implement authorization and confirmation.
- Display commanded, reported, stale, unknown, and fault states correctly.

Kath must not make switches operational merely because the UI exists. The app must not send commands to firmware until protocol and safety implementation are ready. When actual brooder UI work begins, replace the old exclusion requirement in `incubator_only_ui_test.dart` with tests asserting both chambers are represented correctly; do not simply delete the test.

### 2. Physical brooder and fan

The product inventory question is resolved: design for a brooder chamber and dedicated fan. Still do not assign a pin or relay based on owner confirmation alone. The checklist must establish:
- Actual fan model and electrical ratings.
- Relay or driver mapping.
- Pin assignment and polarity.
- Power budget and shared supply constraints.
- Airflow direction and intended operation.
- Sensor location and brooder environmental requirements.

Fan is now an intended product capability, not a hypothetical feature; actual firmware control remains gated by hardware verification.

### 3. Mary Charlyn Aguirre

Add her as the named physical safety approval authority in:
- `SAFETY_REQUIREMENTS.md`
- `ACCEPTANCE_MATRIX.md`
- `PHYSICAL_AND_HARDWARE_CHECKLIST.md`

Her sign-off is required before heater-connected physical operation and acceptance of independent over-temperature protection. This does not replace engineering responsibility: firmware/hardware engineers still document design, test results, and evidence presented for approval.

### 4. Farm owner only

This is the most important authorization change. Recommended policy:

| Role | View monitoring | Change desired settings | Start/stop lifecycle |
| --- | --- | --- | --- |
| Farm owner | Yes | Yes | Yes |
| Operations/admin | Yes, subject to access policy | No | No |
| Monitor | Yes | No | No |
| Device/controller | Local execution only | Validates configuration | Executes authorized requests |

The farm owner is the only role allowed to initiate operational changes through the application.

D44's existing operations-admin override must not silently survive this policy. Phase 2 must inspect the relevant RPCs and authorization paths. Any existing admin override should be removed or restricted through an additive, tested migration. Do not just hide admin buttons in Flutter; authorization must be enforced by the backend as well.

Preserve an audited maintenance pathway for technical administrators, but it must not grant authority to change farm operating settings or initiate/stop lifecycle operations. Emergency physical intervention is a separate safety procedure, not an application-role exception.

## Revised Phase 2 order

1. **Owner decisions and product scope:** freeze brooder inclusion, farmer-facing visibility, farm-owner authority, and named safety approver.
2. **Hardware and safety specification:** document physical brooder/fan inventory as owner-reported, then define verification requirements, safe states, independent protection.
3. **Canonical firmware decision:** select advanced `arduino-smarthatch` as candidate baseline and define removal of unsafe overrides/fault behavior.
4. **Protocol v1 and shared fixtures:** commands, responses, telemetry, identity, idempotency, readiness, unknown-state semantics.
5. **Authorization and configuration contract:** resolve farm-owner-only authority, D44 conflicts, desired-versus-active settings.
6. **Frontend and backend implementation plans:** Kath defines brooder UI against approved contract; backend defines additive migration and authorization corrections.
7. **Shared acceptance and integration plan:** test fixtures, branch ownership, software gates, Mary Charlyn Aguirre's physical approval requirement.

Hardware verification and protocol design can proceed in parallel. Pending physical inspection is not permission to invent hardware mappings.

## Confirmed first reviewable branch

- **Branch:** `phase-2/safety-contract-and-protocol-v1`
- **Status:** Approved to proceed
- **Base commit:** `eef9dbf`
- **Target:** `main`
- **Type:** Documentation, architecture decisions, protocol specifications, executable fixtures, test specifications
- **Excluded:** No production database modifications, firmware flashing, or live actuator controls in this first branch.

Additional deliverables for this branch:

| File | Purpose |
| --- | --- |
| `docs/architecture/SAFETY_REQUIREMENTS.md` | Safe states, sensor faults, recovery, independent protection |
| `docs/architecture/HARDWARE_MAP.md` | Incubator and brooder hardware inventory and verification status |
| `docs/architecture/CONTROL_AUTHORITY.md` | Local control authority and component responsibilities |
| `docs/architecture/AUTHORIZATION_MATRIX.md` | Farm-owner-only operational permissions |
| `docs/architecture/CONFIGURATION_AUTHORITY.md` | Desired versus active settings |
| `docs/protocol/PROTOCOL_V1.md` | Shared command, response, and telemetry contract |
| `docs/protocol/fixtures/` | Golden protocol fixtures |
| `docs/frontend/BROODER_UI_SPEC.md` | Kath's farmer-facing brooder interface requirements |
| `docs/quality/ACCEPTANCE_MATRIX.md` | Separate software and physical acceptance gates |
| `docs/quality/AGENT_OWNERSHIP.md` | File ownership and integration sequence |

## Three remaining clarifications requested before implementation details are frozen

1. **Brooder UI placement:** Should Kath integrate the brooder as a separate chamber section within the existing Active Incubation experience, or as a separate Brooder page? GPT prefers a separate chamber section initially, with independent lifecycle and status.
2. **Farm-owner identity:** Does the existing owner role represent the farm owner, or is that currently the Syntaxure Labs/platform owner? This distinction is essential before changing D44 authorization; do not confuse platform ownership with farm ownership.
3. **Mary's approval process:** Should her sign-off be recorded directly in the physical checklist with date, evidence reference, and approval status? GPT recommends yes.

GPT recommends proceeding with the branch now while treating these three questions as explicit open items in its documentation.

## Final engineering principle

Brooder is no longer an optional feature, but neither is safety. Build its product interface in parallel without allowing the interface to get ahead of hardware and firmware capabilities.
