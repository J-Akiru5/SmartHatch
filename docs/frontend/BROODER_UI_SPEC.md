# Brooder UI Specification — Product, State, and Safety Constraints

- **Date:** 2026-12-29
- **Status:** Phase 2 draft; not approved; no UI implemented and no UI tests run
- **UI design owner:** Kath (Kat Frontend). Kath owns design decisions; this file is a constraints record, not a wireframe.
- **Contract owners:** Principal Architect (protocol coherence/integration), Protocol Engineer (protocol semantics), Safety/QA Engineer (acceptance criteria), Backend Engineer (authorization enforcement).
- **Basis:** `docs/phase-1/STATUS_REPORT_FOR_GPT.md`, `docs/phase-1/OWNER_DECISIONS_2026-12-29.md`, `docs/phase-1/RBAC_REFERENCE_2026-12-29.md`, `docs/phase-1/GPT_RESPONSE_2026-12-29.md`, `docs/phase-1/GPT_RESPONSE_2026-12-29_FOLLOWUP.md`.

## 1. Purpose and ownership

This document records the product, state, authorization, safety, and data constraints the brooder interface must satisfy. It deliberately does **not** prescribe layout, placement, navigation, component choices, visual design, wording, or interaction mechanics.

- **Kath owns UI design decisions.** Layout, placement, navigation, visual language, responsive behavior, component selection, and interaction details are delegated to Kath.
- **This file is constraints, not wireframes.** Where this document says a control or state must exist, how it is presented is Kath's call unless it affects safety or contract semantics.
- **Kath consumes contract outputs.** Protocol fields, readiness rules, authorization decisions, and safety behavior come from the approved Phase 2 contract documents and must not be invented in the UI layer.
- **No implementation in this increment.** Phase 2 produces specifications only. No UI may send commands to firmware until the protocol and safety implementation are ready (Stage B gate, Section 6).

## 2. Product scope and settled owner decisions

| Decision (recorded 2026-12-29) | Effect on the UI |
| --- | --- |
| Brooder is part of the farmer-facing product; Kath builds it. | Brooder is an explicit product capability, no longer hidden or excluded from the app. |
| UI placement is delegated to Kath. | Separate Brooder page versus chamber section within the current experience is Kath's decision. |
| Brooder chamber and dedicated brooder fan are owner-reported present. | Design for both, but treat identity, ratings, pin/relay mapping, polarity, and airflow as unverified until physical evidence exists. |
| Farm owner (per-batch owner) only may change desired incubator/brooder settings and initiate or stop batch or brooder lifecycle. | Controls are owner-only; monitor and other roles never receive operational controls. |
| Monitor is read-only with a provisional result path. | Monitor can view shared batch/brooder status; cannot change settings, acknowledge faults, or start/stop anything. |
| Stranger, unverified, or anonymous accounts have no access. | No content or control is exposed to unauthenticated/unverified users; enforcement is server-side. |
| There is no global admin role. | Admin screens are demo-only; planned admin scopes are not live; nothing should appear as a working admin override. |
| D44 `operations` admin override conflicts with farm-owner-only policy. | Must be reconciled server-side before settings/lifecycle controls ship; UI must not expose the override as operational. |
| Mary Charlyn Aguirre is the named physical safety approval authority. | UI never claims physical safety or physical verification on her behalf; physical tests remain NOT STARTED. |
| Local control authority; no cloud actuator command queue in this increment. | The app does not present cloud remote actuation or a queued command console as a live feature. |
| Candidate firmware is advanced `arduino-smarthatch`; v20/legacy frozen; ESP32 v2 candidate bridge. | No UI may depend on frozen legacy protocol dialects or unverified board behavior. |

## 3. Chamber independence and lifecycle rules

- **Independent status.** Incubator and brooder each have separate readiness, sensor, actuator, fault, and lifecycle state. Brooder state is never inferred from incubation day, hatch date, batch completion, Finish Batch, device reset, or boot.
- **Explicit lifecycle.** Brooder start and stop require explicit operator actions (`START_BROODER` and `STOP_BROODER` in the protocol), each with operator confirmation before a command is sent.
- **No automatic activation.** The brooder must never start automatically from hatch date, elapsed day, batch completion, incubation finish, reset, boot, simulation preset, or an already-running incubator.
- **Stop is not emergency stop.** `STOP_BROODER` stops the brooder lifecycle. It is not a system-wide emergency stop; fault safety response is a separate local safety behavior.
- **Simultaneous operation.** Incubator and brooder can be shown as operating simultaneously only where separate hardware, power capacity, and the approved interlock policy permit it. The UI must not imply simultaneous capability before that policy is verified.
- **Capability-gated controls.** When a capability is unconfirmed, unmapped, or the contract is not ready, the related control is disabled or visibly unavailable with an honest reason (for example capability unverified or contract not ready). It must not be rendered as a normal working control or as an OFF state.
- **Brooder fan is conditional.** Owner reports a dedicated brooder fan exists, but pin/relay mapping, polarity, and operation are unverified. The UI must not present an operable fan control, or claim fan state, until device capability is confirmed and mapped. Kath decides how the unavailable presentation looks, subject to this constraint.
- **Existing incubation behavior preserved.** The current `Start Incubation` control stays disabled with honest copy until its separate gate is met. No Stage A UI path may call batch creation/start RPCs or hardware commands.

## 4. Authorization expectations

| Actor | View | Change desired settings | Start/stop batch or brooder lifecycle | Notes |
| --- | --- | --- | --- | --- |
| Farm owner (per-batch owner) | Own batch | Yes | Yes | Only role with operational authority; actions require confirmation and produce an audit record. |
| Monitor | Shared batches only | No | No | Read-only monitoring and provisional hatch count; result waits for owner confirmation. |
| Stranger / unverified / anonymous | None | No | No | Verified, non-anonymous email required; server-side RLS and RPC enforcement. |
| Planned catalog/operations admin scopes | Not live | Must not grant farm operational authority | Must not grant farm operational authority | Demo-only surfaces must not look like live controls; D44 override reconciliation is tracked in `ACCEPTANCE_MATRIX.md`. |
| Device identity (ESP32) | Telemetry/settings path only | Validates/serves authorized config | Executes authorized requests locally | Per-device key stored hashed server-side; not a human role and never an owner/monitor/admin. |

- Hiding or disabling controls in Flutter is **not** authorization. The backend and local controller enforce permissions; the UI must handle a denied or failed request without pretending the state changed.
- The UI must not offer an operations/admin bypass, a maintenance override of farm settings, or any path that grants an app role emergency physical authority.
- Emergency physical intervention is a separate documented safety procedure, not an application role exception.

## 5. Required UI state model

These states come from the protocol and safety contract. The UI must represent them explicitly; missing, unknown, or stale data must never be collapsed into a normal OFF/ON reading.

| Domain | Required states | UI constraints |
| --- | --- | --- |
| Device readiness | `ready`, `not_ready`, `degraded`, `fault` | Never derive readiness from an open port or any telemetry frame. Readiness requires compatible protocol/firmware versions, valid device and batch identity, required sensors present with valid/fresh readings, validated actuator configuration, no blocking latched fault, valid configuration loaded, and completed local safety initialization. Evaluated per chamber; brooder unavailability does not automatically make a safe incubator unavailable unless a verified shared hardware/power constraint exists. |
| Sensor validity and freshness | `valid`, `invalid`, `stale`, `missing` | Show value, validity, and freshness/age; never display missing/invalid as 0, a normal reading, or a stale value as live. Sensor failure is explicit, not silently blank or replaced with a default. |
| Actuators | `commanded_state` and `reported_state`, each `on` / `off` / `unknown` | Unknown is never shown as OFF. Commanded and reported are distinct. A controller ACK proves receipt/application by firmware, not physical operation. "Physically verified" must not be displayed unless an independent feedback mechanism exists and is implemented; none exists today. |
| Turning | `active`, `inactive`, `unknown`, plus last turning event | Commanded schedule or an ACK is not proof the servo moved. Reviewed firmware has no position feedback; do not present turning completion as physically verified. |
| Brooder lifecycle | `running`, `stopped`, `unknown`, plus explicit lifecycle/transition state | Independent from incubation. Never infer from day count, hatch date, batch status, or prior session. |
| Fault / unknown / stale | Explicit fault (including latched fault), unknown, stale, disconnected | Keep fault and stale status visible until cleared by protocol rules. Disconnected, stale, or faulted must not look normal/online. |
| Command outcomes | `applied`/accepted, `rejected`, `invalid`, `expired`, `busy`, `outcome_unknown` | Pending command is "commanded — unverified" until a valid controller response arrives. `rejected` (controller deliberately refused) is distinct from timeout/`outcome_unknown` (no conclusive response). Timeout must read "Outcome unknown", never "Failed" or "ERR". Retries reuse the same `command_id` and `idempotency_key`. |
| Configuration | Desired (Supabase authorized/audited) vs active (controller validated) version | Show both versions and any mismatch; never show desired as active or applied before controller readback. Cloud desired configuration cannot override local physical safety limits; rejected configuration must surface its rejection reason and leave active state honest. On reset or lost config, controller uses last-known-good local config or reports not-ready/fault explicitly. |
| Simulation vs hardware | Simulated/mock vs real hardware vs cloud snapshot | Simulator and mock data must be visibly labelled at all times and never mixed with live/cloud readings. Local serial readings are not mixed into cloud readings. Mock state must never be presented as device state. |

- These rules replace current behaviors identified in Phase 1: absent actuators defaulting to `false`, missing `turning.active` defaulting to `false`, and "any telemetry frame = ready" must not survive into the brooder work.
- Readiness, freshness, and fault evaluation are contract-driven (see `docs/protocol/PROTOCOL_V1.md`), not recalculated from assumptions in widgets.

## 6. Stage A and Stage B

### Stage A — Parallel mock/simulated UI design

- **Purpose:** Design and build the interface in parallel with Phase 2/3 contract and safety work using mock data and clearly labelled simulated states.
- **Allowed:** Screen/widget implementation against mock or fixture data; state presentations for every row in Section 5; local simulated interactions that never leave the mock layer; widget tests using fixtures.
- **Prohibited:** Sending any command to firmware or backend; opening serial to physical hardware; writing device, batch, settings, or lifecycle records; presenting simulator data as live; enabling Start Brooder, Stop Brooder, or actuator controls that can reach hardware.
- **Exit:** Kath's UI design and mock implementation reviewed with state coverage demonstrated by fixtures. Stage A passing is not software integration acceptance and proves nothing physical.

### Stage B — Contract-dependent integration

- **Preconditions:** Protocol v1 and shared fixtures approved; safety implementation and host tests in place; farm-owner-only authorization reconciled and enforced server-side; agreed command semantics available. Physical heater-connected tests are not a precondition for coding against fixtures, but no real hardware operation may occur before the physical validation gate and Mary Charlyn Aguirre's sign-off where required.
- **Integration rules:** Consume the pinned protocol version and shared fixtures under `docs/protocol/fixtures/`; map command results and telemetry into the Section 5 state model; keep producer/consumer boundaries explicit.
- **Commands the UI will eventually call (Stage B only):**
  - `SET_ACTUATOR` — immediate local manual actuator request where permitted.
  - `START_BROODER` / `STOP_BROODER` — brooder lifecycle transitions.
  - `SET_BROODER_CONFIGURATION` / `SET_INCUBATOR_CONFIGURATION` — versioned configuration updates with validation and readback.
  - `REQUEST_STATUS` — read-only full status/readiness request.
- **Distinct semantics:** Actuation, lifecycle, configuration, and status requests have distinct validation and authorization rules; the UI must not treat them as interchangeable.
- **Confirmation and audit:** Starting/stopping brooder lifecycle and other physical-effect commands require deliberate operator confirmation (which command, chamber, device, and batch). Confirmation cannot be pre-selected, bypassed, or assumed from an earlier action; cancelling leaves state unchanged. The audit record covers actor, batch, device, command identity, time, and result/outcome. Exact confirmation UI mechanics are Kath's decision within these constraints.
- **No cloud command queue:** Local control authority applies; the app does not send actuator commands through a cloud queue, and must not imply that cloud settings changes immediately actuate hardware.

### Must not be shown until implemented and verified

- "Physically verified" actuator, turning, heater, fan, or brooder state.
- Live readings or readiness derived from empty/incomplete telemetry or an open port.
- "Online"/healthy status derived from a stale cloud row or a bench-bridge fallback while the controller link is down.
- Any brooder fan toggle or fan state until fan capability is physically confirmed and mapped in firmware.
- A cloud actuator command queue or remote-control path outside local control authority.
- Automatic brooder start from hatching/day/batch/reset/boot, or any incubator auto-start.
- Admin/operations override controls as live functionality while D44 reconciliation is open.
- Enabled Start Incubation, Start Brooder, Stop Brooder, or actuator controls that cannot safely execute; Stage A shows them disabled/unavailable with honest copy.

## 7. Data the UI needs from the contract

- **Telemetry/status envelope:** protocol and firmware version, device identity, active batch identity, monotonic sequence/message counter, timestamp and time source, per-chamber sensor values with validity and sample age, per-actuator commanded and reported states, turning state and last turning event, readiness/fault state, active configuration revision/version, and device capabilities (including brooder chamber and brooder-fan confirmed/mapped status).
- **Command results:** command identity, sequence, stage, result (`applied`, `rejected`, `invalid`, `expired`, `busy`, `outcome_unknown`), error code, and commanded/reported actuator state.
- **Configuration:** desired version and active version, validation/rejection outcome, and readback. Field names and wire encoding are defined by the protocol contract; this document does not invent them.
- **Provenance:** source of data (cloud snapshot, local device, bench bridge, simulator) and freshness must be representable; simulator data must be distinguishable from hardware.

## 8. Test and acceptance requirements for the frontend

Status for all frontend verification is **NOT STARTED** until a future implementation runs it; Phase 2 writes no UI code and runs no tests.

- **State-model tests:** missing fields render unknown, never OFF; readiness requires the complete valid readiness result (empty telemetry never ready); commanded — unverified until a valid controller response; rejected versus outcome unknown distinguished; timeout displays "Outcome unknown"; retries reuse command identity.
- **Chamber tests:** brooder lifecycle confirmation required; no automatic activation from day/hatch/completion/reset/boot; incubator and brooder statuses independent; simultaneous state only when permitted.
- **Honesty tests:** stale/disconnect/fault never masquerades as normal; simulator visibly distinct; lab/bench data labelled; no physically verified claim; no brooder fan control before capability is confirmed/mapped.
- **Authorization tests:** monitor sees read-only view without operational controls; owner-only controls gated; server denial leaves state unchanged and is shown honestly; no admin/operations bypass presented as live.
- **Configuration tests:** desired versus active versions distinct; rejected configuration shown as rejected, not applied.
- **Fixture tests:** consume shared fixtures under `docs/protocol/fixtures/` for valid, invalid, truncated, oversized, unsupported-version, and missing-field messages; old text/JSON dialects are not silently accepted.
- **Replace `test/incubator_only_ui_test.dart` when actual brooder UI work starts.** Do not simply delete it: replace the incubator-only exclusion assertions with tests asserting both incubator and brooder are represented correctly and independently, update its remaining-string-literal and read-only route-audit expectations, and keep honest-labelling coverage.
- **Accessibility:** new brooder UI must pass the existing Flutter accessibility standard and K10 audit expectations (semantics labels, contrast, touch targets, text scaling); status meanings such as unknown/stale/fault/unavailable must not rely on color alone.
- **Evidence:** tests must run in the future implementation branch and record commands and outputs against a commit; fixture tests and widget tests are software evidence only, never physical evidence.

## 9. Open design decisions delegated to Kath

None of the following are decided by this document:

- Whether the brooder is a separate page or a chamber section within the existing Active Incubation experience, and any navigation/route structure.
- Screen hierarchy, layout, component selection, gauges/charts, and how incubator and brooder views are arranged.
- Interaction details for confirmations (dialog, sheet, multi-step flow), error/retry presentation, and how simulation mode is entered/exited.
- Wording and terminology, provided required semantics remain unambiguous (outcome unknown, commanded unverified, reported, simulated, unavailable).
- Visual design, color, typography, iconography, motion, and responsive behavior.
- How unavailable/degraded/fault states are presented visually within the rules above.
- Which Stage A screens and states are built first, coordinated with the Principal Architect and Safety/QA for coverage.

## 10. Status and references

- **Current state:** Draft specification. No brooder UI exists; existing Flutter screens still hide brooder and lack protocol support for the six commands. Tests were not run in Phase 2.
- **Related documents:** `docs/quality/ACCEPTANCE_MATRIX.md`, `docs/quality/AGENT_OWNERSHIP.md`, `docs/phase-1/GPT_RESPONSE_2026-12-29_FOLLOWUP.md`, `docs/phase-1/RBAC_REFERENCE_2026-12-29.md`.
- **Open blockers affecting UI:** protocol/fixture approval; farm-owner-only server reconciliation; brooder fan capability/mapping confirmation; physical verification status NOT STARTED.
