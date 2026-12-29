# SmartHatch Agent Ownership, Branch Strategy, and Integration Contract

- **Date:** 2026-12-29
- **Status:** Phase 2 draft; not approved; no implementation performed in this increment
- **Branch:** `phase-2/safety-contract-and-protocol-v1`, based on `main` snapshot `f59a9ac`
- **Owner:** Principal Architect (contracts and integration)
- **Basis:** `docs/phase-1/STATUS_REPORT_FOR_GPT.md`, `docs/phase-1/OWNER_DECISIONS_2026-12-29.md`, `docs/phase-1/RBAC_REFERENCE_2026-12-29.md`, `docs/phase-1/GPT_RESPONSE_2026-12-29.md`, `docs/phase-1/GPT_RESPONSE_2026-12-29_FOLLOWUP.md`
- **Related:** `docs/quality/ACCEPTANCE_MATRIX.md`, `docs/frontend/BROODER_UI_SPEC.md`

## 1. Roles and decision rights

| Role | Agent | Owns | Boundaries |
| --- | --- | --- | --- |
| Principal Architect | Principal Architect agent | Shared contract coherence, architecture decisions, branch/integration order, conflict resolution, integration reports; `CONTROL_AUTHORITY.md`, `CONFIGURATION_AUTHORITY.md`, `AGENT_OWNERSHIP.md` | Integrates and reviews; does not silently rewrite another owner's layer, override Safety/QA verdicts, or overrule owner/safety authority. |
| Firmware Engineer | Firmware Engineer agent | Candidate Uno firmware (`arduino-smarthatch` baseline), local control/safety behavior, actuator/turning/config handling, host tests; `SAFETY_REQUIREMENTS.md`, `HARDWARE_MAP.md` | Does not change protocol semantics unilaterally, enable hardware control before gates, or keep force-ON bench overrides in a connectable image. |
| Protocol Engineer | Protocol Engineer agent | Protocol v1 semantics, encoding/decoding and message contracts across Dart/ESP32/Uno interfaces, shared fixtures, ESP32 v2 bridge transport/protocol; `PROTOCOL_V1.md`, `docs/protocol/fixtures/**` | Does not weaken Uno local safety or invent hardware mappings; ESP32 changes stay within candidate bridge scope. |
| Safety/QA Engineer | Safety/QA Engineer agent | Acceptance matrix, fault/test matrix, software-vs-physical separation, independent verification, physical test records; `ACCEPTANCE_MATRIX.md` | Reports `FAIL`/`NOT VERIFIED` without pressure to pass; does not self-approve its own code changes or replace Mary's safety sign-off. |
| Backend Engineer | Backend Engineer agent | Supabase migrations/functions/scripts and backend tests; farm-owner-only RLS/RPC reconciliation, config desired/versioning/audit, migration reproducibility, `latest_reading`; `AUTHORIZATION_MATRIX.md` | No production MAIN changes, no secret exposure, no hosted changes without authorization; no cloud actuator queue. |
| Kat Frontend | Kat (Kat Frontend) | Flutter UI/UX design and implementation, `BROODER_UI_SPEC.md`, screens/widgets/controllers/presentation, UI tests | Does not invent protocol fields or authorization; no commands until Stage B gate; UI design decisions (layout/placement/navigation/visuals) belong to Kath. |
| Owner | Master Jeff | Product/physical-owner decisions: scope, UI delegation, farm-owner-only policy, safety approver designation, owner-reported hardware | Only the owner resolves new product scope, policy changes, or physical facts; agents record decisions and do not invent them. |
| Safety approval authority | Mary Charlyn Aguirre | Approval of independent over-temperature protection and heater-connected physical test acceptance | External approval authority, not an implementation agent. Sign-off pending; recorded with date, evidence reference, status. |
| Device identity | ESP32 per-device credential | Authenticating device telemetry/settings/authorized-request handling | Not a human or agent role. Per-device key stored hashed server-side; no owner/monitor/admin rights; cannot initiate user actions; local execution only. |

- Each layer owner is the sole writer for their files. Reviewers raise changes through review comments or a handoff; they do not edit another owner's files directly.
- Every agent consumes the same approved contract version. No parallel private dialect or "temporary" divergence.

## 2. File and directory ownership

### Phase 2 branch (documentation and fixtures)

| Path | Owner | Reviewers / rules |
| --- | --- | --- |
| `docs/architecture/SAFETY_REQUIREMENTS.md` | Firmware Engineer | Safety/QA + Principal Architect; Mary Charlyn Aguirre approval authority for safety acceptance |
| `docs/architecture/HARDWARE_MAP.md` | Firmware Engineer | Safety/QA + owner inputs; unknowns stay explicit |
| `docs/architecture/CONTROL_AUTHORITY.md` | Principal Architect | Firmware Engineer + Protocol Engineer |
| `docs/architecture/AUTHORIZATION_MATRIX.md` | Backend Engineer | Principal Architect + Safety/QA |
| `docs/architecture/CONFIGURATION_AUTHORITY.md` | Principal Architect | Backend Engineer + Firmware Engineer + Protocol Engineer |
| `docs/protocol/PROTOCOL_V1.md` | Protocol Engineer | Principal Architect + Firmware Engineer + Kat Frontend |
| `docs/protocol/fixtures/**` | Protocol Engineer | Shared read-only fixtures for all agents; changes require contract review |
| `docs/frontend/BROODER_UI_SPEC.md` | Kat Frontend | Principal Architect + Safety/QA |
| `docs/quality/ACCEPTANCE_MATRIX.md` | Safety/QA Engineer | Principal Architect; gate statuses need evidence |
| `docs/quality/AGENT_OWNERSHIP.md` | Principal Architect | All role owners |
| `docs/phase-1/**` | Frozen historical record | Read-only reference; no edits without explicit owner/architect instruction |

Deliverables listed above are the Phase 2 contract set; files not yet present are still reserved to their named owner. No agent writes code, migrates DB, flashes, or deploys in this branch.

### Future implementation branches (reserved ownership)

| Path / area | Owner | Notes |
| --- | --- | --- |
| `docs/firmware/arduino-smarthatch/**` | Firmware Engineer | Candidate Uno firmware + Uno host tests. |
| `docs/firmware/esp32-smarthatch-v2/**` | Protocol Engineer | Candidate bridge baseline; coordinate Uno UART interface with Firmware Engineer. |
| `docs/firmware/arduino-v20-stable/**`, `docs/firmware/esp32-smarthatch/**`, `arduino/SmartHatch_Uno/**`, `arduino/SmartHatch_Combined/**` | Frozen historical references | Do not modify, merge features from, or flash as part of Phase 3 unless the owner explicitly re-scopes. |
| `lib/protocol/**` (new), shared protocol codec/readiness/transport semantics (`lib/services/arduino_protocol.dart`, `lib/services/arduino_readiness.dart`, serial framing/transport) and `test/protocol/**` | Protocol Engineer | Dart consumer of contract/fixtures. Kat consumes its outputs in UI layer. |
| `lib/screens/**`, `lib/widgets/**`, `lib/controllers/**`, `lib/models/**`, `lib/theme/**`, `lib/navigation/**`, `lib/dialogs/**` and UI tests outside `test/protocol/**` | Kat Frontend | Presentation, state display, confirmations; consumes protocol APIs. `test/incubator_only_ui_test.dart` is replaced (not deleted) by Kath when brooder UI work starts. |
| `supabase/migrations/**`, `supabase/functions/**`, `supabase/scripts/**`, backend tests | Backend Engineer | Additive migrations first; reproducible local bootstrap; no secret logging. |
| `supabase/drafts/v2-start-stop/**` | Preserved reference | Ignore for this increment; do not delete or activate without owner/architect decision. |
| `docs/quality/**` evidence records, future physical test records | Safety/QA Engineer | Tester/date/evidence; Mary Charlyn Aguirre sign-off fields where required. |
| Build/CI and integration reports | Principal Architect with Safety/QA | Reproducible evidence tied to commit SHA. |

- Every task names its owned files before work starts. If two branches touch the same file (for example protocol fixtures or shared models), the Principal Architect records the overlap and sequences the change through the fixture/contract owner.
- Shared fixtures are consumed read-only by Dart, ESP32, and Uno tests; no consumer edits a fixture to make its own test pass.

## 3. Branch strategy and review gates

- **Current increment:** `phase-2/safety-contract-and-protocol-v1` from `main` snapshot `f59a9ac`. Type: documentation, architecture decisions, protocol specifications, executable fixtures, test specifications. Excluded: application code changes, production database modifications, firmware flashing, live actuator control, deployments.
- **Review gate:** every increment is reviewed by the Principal Architect and affected role owners; product/policy changes also require Master Jeff's decision. No push or merge of unreviewed work. Preserve original Git history; no force-push, history rewriting, or wholesale architecture replacement.
- **After Phase 2 approval (target `main`, reviewed merge):** create Phase 3 implementation branches from the approved base, one bounded task per branch, e.g.:
  - `phase-3/canonical-uno-safety` — Firmware Engineer; first implementation increment.
  - `phase-3/protocol-v1-impl` (or split ESP32 bridge/Dart protocol work) — Protocol Engineer.
  - `phase-3/backend-auth-config-reconciliation` — Backend Engineer.
  - `phase-3/brooder-ui-stage-a` — Kat Frontend; mock/simulated only, may start earlier once coordinated.
  - `phase-3/flutter-protocol-brooder-stage-b` — Kat Frontend; contract-dependent integration only after protocol + safety implementation are ready.
  - Names are proposed; the Principal Architect confirms each branch/scope before creation.
- **Reviewable increments:** small, coherent changes; no mega-branch; no merging a branch whose required checks failed or are unverified. Software verification (`G3`) and physical validation (`G4`) remain separate gates and sign-offs.

## 4. Integration sequence and dependencies

1. **Owner decisions and product scope** — recorded 2026-12-29 in `docs/phase-1/OWNER_DECISIONS_2026-12-29.md` (brooder in farmer-facing product, Kath owns UI, farm-owner-only, Mary named approver, owner-reported brooder/fan).
2. **Phase 2 contracts** — SAFETY_REQUIREMENTS and HARDWARE_MAP (unknowns explicit) → CONTROL_AUTHORITY → AUTHORIZATION_MATRIX (D44 reconciliation design) and CONFIGURATION_AUTHORITY → PROTOCOL_V1 and shared fixtures → BROODER_UI_SPEC, ACCEPTANCE_MATRIX, AGENT_OWNERSHIP. Hardware verification and protocol design may proceed in parallel; pending physical inspection is never permission to invent mappings.
3. **Phase 2 approval gate (G1)** — reviewed contract set approved; owner confirms open policy items; no code before approval.
4. **Phase 3 implementation, dependency-ordered:**
   - Canonical Uno safety firmware + host tests (`phase-3/canonical-uno-safety`): first, because protocol and UI behavior depend on local safety semantics.
   - Protocol v1 implementation, shared fixtures executable across Dart/ESP32/Uno, and ESP32 v2 bridge protocol work: depends on protocol v1 approval and Uno interface; can run against fixtures alongside firmware, integrated after interface stability.
   - Backend additive migrations, authorization reconciliation, config versioning/audit, `latest_reading`, local migration bootstrap: depends on authorization/configuration contracts; hosted TEST verification separately authorized; MAIN untouched.
   - Frontend: Stage A mock UI may proceed in parallel (no hardware/backend writes); Stage B integration depends on approved protocol v1, ready safety implementation, and reconciled authorization.
5. **Software verification gate (G3)** — ACCEPTANCE_MATRIX Section 3 all `PASS` with reproducible integration report.
6. **Physical validation gate (G4)** — ACCEPTANCE_MATRIX Section 4 checklist executed with documented setup/expected/observed/evidence/tester/date; Mary Charlyn Aguirre sign-off where required; no critical hazard open.
7. **Final acceptance (G5)** — ten criteria `PASS`; residual risks recorded; owner acceptance. No cloud actuator command queue in this increment; local control authority applies.

## 5. Handoff contract

Every task handoff, PR description, or milestone record must state:

- **Objective:** task, acceptance criteria, and contract/requirement IDs.
- **Location:** repository, branch, worktree path, base commit, and current commit SHA.
- **Files:** files owned/changed and overlap check with other branches.
- **Decisions:** what was decided or assumed; mark verified facts versus inference.
- **Tests/evidence:** exact commands and results, or `NOT RUN` with reason; fixture/log/screenshot references; software versus physical evidence clearly separated.
- **Blockers:** open questions, stop conditions hit, dependencies, and needed reviewer/approver.
- **Next step:** next executable action and integration readiness.

The parent/integrator verifies handoffs; agent prose alone is not evidence.

## 6. Stop conditions and escalation

Stop the affected work, record the blocker, and escalate (Principal Architect + owner; Safety/QA + Mary Charlyn Aguirre for safety matters) when any of these occurs:

- **Unknown hardware mapping:** pin, relay, polarity, sensor type, or actuator role is unknown or unverified (including brooder fan and D5/D8/D9/D11 roles). Never assign or energize based on a software symbol, pin constant, or owner report alone.
- **Conflicting firmware:** board/image identity conflicts, variant ambiguity, or any bench/fault override that can energize a heater or output. Do not flash, merge variants casually, or call an image safe without evidence.
- **Protocol incompatibility:** conflicting command/field interpretation, unsupported version, legacy frame needing silent reinterpretation, or missing fixture coverage. Do not invent fields or accept old dialects silently.
- **Unspecified safety threshold:** temperature limit, hysteresis, recovery interval, timeout, or trip point lacks approved definition/evidence. Do not invent numeric values or constants.
- **Risk of energizing hardware:** any request to flash, wire, or drive real loads without explicit authorization, documented procedure, heater-disconnected/dummy safeguards, and Mary's sign-off before heater-connected work. Stop immediately on checklist A9 hazards (smoke, odor, abnormal heat, chatter, unexpected movement, reset/brownout, leak).
- **Authorization conflict:** D44 `operations` override versus farm-owner-only policy is not yet reconciled; do not build new settings/lifecycle controls on unresolved authority, and never rely on hidden UI as enforcement.
- **Environment/database risk:** hosted deployment state contradiction, production MAIN risk, or request to operate without authorization. Do not touch production, print secrets, or deploy to test policy.
- **Coordination breach:** overlapping writes, foreign worktree edits, unreviewed push/merge, or dirty target worktree. Stop and coordinate ownership.

When stopped, continue only safe, independent work; record the deferral. Never fabricate a pass or route around a gate.

## 7. Owner decisions, open items, and current status

- **Settled owner decisions (2026-12-29):** brooder is in the farmer-facing product and Kath builds it; UI layout/placement/interaction delegated to Kath; brooder chamber and dedicated fan exist per owner report; farm owner (per-batch owner) only changes desired settings and initiates/stops batch or brooder lifecycle; monitor read-only/provisional; stranger/unverified/anonymous no access; no global admin; admin screens demo-only; planned admin scopes not live; Mary Charlyn Aguirre is the physical safety approval authority; local control authority with no cloud actuator command queue; candidate firmware is advanced `arduino-smarthatch`, v20/legacy frozen, ESP32 v2 candidate bridge.
- **Open items:**
  - D44 `operations` override must be reconciled server-side with farm-owner-only policy — Backend Engineer + Principal Architect.
  - Brooder fan and chamber physical identity, pin/relay mapping, polarity, ratings, power budget, airflow — Firmware Engineer + Safety/QA + qualified person.
  - Full physical checklist is NOT STARTED; independent over-temperature protection unverified; Mary's sign-off pending — Safety/QA + Mary.
  - Safety thresholds, hysteresis, recovery intervals, and fault policy detail to be approved from engineering/hardware evidence — Firmware Engineer + Safety/QA + Mary.
  - Backend migration gaps (`latest_reading`, prerequisites, 6-parameter `start_incubation`) and hosted TEST verification separately authorized; MAIN untouched — Backend Engineer.
  - Protocol v1 and fixtures pending review/approval; no cloud command queue; draft `v2-start-stop` preserved — Protocol Engineer + Principal Architect.
  - UI layout decisions pending Kath; Stage A mock work can proceed; Stage B blocked on contract/safety/authorization; brooder fan UI blocked on capability confirmation — Kat Frontend.
- **Current status:** Phase 2 documentation drafting under way; no builds, tests, database operations, hardware access, flashing, commits, or pushes performed by this drafting task. Gate statuses remain as recorded in `ACCEPTANCE_MATRIX.md`.
