# SmartHatch Acceptance Matrix

- **Date:** 2026-12-29
- **Status:** Phase 2 draft; not approved; Phase 2 runs no builds, tests, database operations, or hardware work
- **Owner:** Safety/QA Engineer (matrix and independent verification); Principal Architect (integration gates)
- **Physical safety approval authority:** Mary Charlyn Aguirre (owner-designated); sign-off pending
- **Basis:** `docs/phase-1/STATUS_REPORT_FOR_GPT.md`, `docs/phase-1/PHYSICAL_AND_HARDWARE_CHECKLIST.md`, `docs/phase-1/OWNER_DECISIONS_2026-12-29.md`, `docs/phase-1/RBAC_REFERENCE_2026-12-29.md`, `docs/phase-1/GPT_RESPONSE_2026-12-29.md`, `docs/phase-1/GPT_RESPONSE_2026-12-29_FOLLOWUP.md`
- **Related:** `docs/quality/AGENT_OWNERSHIP.md`, `docs/frontend/BROODER_UI_SPEC.md`

## 1. Status vocabulary and evidence rules

| Status | Meaning |
| --- | --- |
| `NOT STARTED` | No verification attempt or required artifact exists yet. |
| `NOT VERIFIED` | A claim, partial check, or draft exists, but evidence is missing, insufficient, contradictory, or not reproducible. |
| `PASS` | Direct recorded evidence exists for the named commit/tree or hardware/checklist row, with the required artifacts below. |
| `FAIL` | Incorrect or unsafe behavior was observed, or a mandatory requirement is known not to be met. |

- **No false pass.** Software `PASS` requires a recorded command/output and commit/tree SHA in an integration report. Physical `PASS` requires a completed checklist row with setup, expected result, observed result, evidence reference, tester, and date. Compiled firmware, source review, README claims, a software ACK, or simulator behavior are never physical evidence.
- **Software and physical acceptance are separate.** Criterion 9 (software integration tests pass) and criterion 10 (physical tests documented and passed) are independent; criterion 9 can be `PASS` while criterion 10 remains `NOT STARTED`. Neither substitutes for the other.
- **Missing evidence maps down, never up.** Untested work is `NOT STARTED`; unverified or incomplete claims are `NOT VERIFIED`. A known unmet requirement is `FAIL`. Statuses are updated only with evidence attached.
- **Physical checklist vocabulary.** Individual checklist rows may use `PASS`, `FAIL`, `NOT VERIFIED`, `NOT INSTALLED`, `N/A` per `PHYSICAL_AND_HARDWARE_CHECKLIST.md`. `NOT INSTALLED`/`N/A` require confirmed physical absence and approval and must not be used for the brooder, which the owner reports exists and which is now in scope.
- **Baseline status.** Phase 1 ran no tests, builds, hardware checks, or database operations. Phase 2 changes documentation only. No software or physical row below is `PASS`. Existing test files or README pass reports remain `NOT VERIFIED` until rerun and extended.
- **No invented facts or thresholds.** Acceptance limits (temperature, hysteresis, recovery intervals, trip points, tolerances) must come from approved engineering/safety documents and actual measurements, never from an agent's assumption.

## 2. Phase gates

| Gate | Entry criteria | Exit evidence | Current status | Blocking items |
| --- | --- | --- | --- | --- |
| G1 — Phase 2 contract approved | Owner decisions recorded (done 2026-12-29) | Approved `SAFETY_REQUIREMENTS`, `HARDWARE_MAP`, `CONTROL_AUTHORITY`, `AUTHORIZATION_MATRIX`, `CONFIGURATION_AUTHORITY`, `PROTOCOL_V1` + shared fixtures, `BROODER_UI_SPEC`, `ACCEPTANCE_MATRIX`, `AGENT_OWNERSHIP`; review records | `NOT VERIFIED` (drafting in progress; no approval) | D44 authorization reconciliation; protocol/fixture review; documented unknown hardware; owner sign-off on policy items |
| G2 — Phase 3 implementation entry | G1 `PASS`; safety requirements specified with host-side test plan; canonical baseline explicitly chosen (candidate `arduino-smarthatch`); no bench override can energize; bounded agent scopes and shared acceptance tests | Approved implementation task contracts; baseline identity; test scaffold/review | `NOT STARTED` | G1; canonical Uno safety spec; fixture implementation |
| G3 — Software verification | G2 satisfied and implementation branches complete | Software verification matrix (Section 3) all `PASS`; reproducible integration report with commands, outputs, commit SHA; criterion 9 met | `NOT STARTED` | Implementation not started; protocol/fixtures not executable; migration-chain gaps |
| G4 — Physical validation | Approved firmware candidate, harness, and documented procedures; no critical hazard open; Mary Charlyn Aguirre approval where required | Completed checklist Part A/B (Section 4), observed values, evidence, tester/date, conflict closure, required signatures; criterion 10 met | `NOT STARTED` | All Section 4 rows; independent over-temperature protection; heater-connected authorization |
| G5 — Final acceptance | G1–G4 `PASS`; all ten GPT acceptance criteria (Section 5) `PASS`; owner acceptance | Signed acceptance record referencing evidence and residual risks | `NOT STARTED` | All gates above |

## 3. Software verification matrix

All rows are `NOT STARTED` as acceptance evidence. Phase 1/2 ran nothing; existing partial tests (ESP32 native, Flutter, backend harness) do not cover these required cases and are `NOT VERIFIED`. Each row's evidence is a test report/log linked to the implementation commit SHA with exact commands and results.

### 3.1 Firmware host tests (Uno candidate)

| ID | Required verification case | Trace | Owner | Evidence required | Status |
| --- | --- | --- | --- | --- | --- |
| FW-01 | Sensor invalid/missing/out-of-range/stale behavior: heater never forced ON; defined safe state; explicit fault; no temperature/humidity published as valid; no automatic heating recovery until approved recovery conditions (valid readings over stability interval plus reset/acknowledgement where required) | GPT 3, GPT 11; criterion 8 | Firmware Engineer | Host test log + fault-matrix cases, commit SHA | `NOT STARTED` |
| FW-02 | Startup/reset output initialization: all outputs inactive before/through boot and reset; no energizing before safety initialization completes | GPT 2, GPT 11; checklist C3/C4/H3 | Firmware Engineer | Host tests for boot/reset paths, commit SHA | `NOT STARTED` |
| FW-03 | Fault latching and recovery: faults latch visibly; no silent clear; recovery only via approved conditions/acknowledgement | GPT 3, GPT 11 | Firmware Engineer | Host tests incl. DHT failure, implausible reading, recovery | `NOT STARTED` |
| FW-04 | Heater control boundaries and hysteresis: setpoints/thresholds from approved configuration; no invented defaults; safety limits enforced locally and not overridable by cloud config | GPT 3, GPT 9, GPT 11 | Firmware Engineer | Host boundary tests + approved threshold reference | `NOT STARTED` |
| FW-05 | Invalid configuration rejection and recovery: atomically reject invalid/unsafe config; no partial apply; EEPROM/last-known-good recovery or explicit not-ready/fault; reported active version | GPT 9, GPT 11 | Firmware Engineer | Host tests for validation, rejection, EEPROM recovery/readback | `NOT STARTED` |
| FW-06 | Turning schedule/lifecycle boundaries: day/date/interval boundaries, missing/invalid RTC does not trigger schedules, safe park/travel limits, no completion claim without feedback | GPT 11; checklist F1–F4, G2 | Firmware Engineer | Host tests for schedule/lifecycle edges | `NOT STARTED` |
| FW-07 | Command validation/expiry/dedup/idempotency: identity/sequence checks, expired rejection, duplicate does not re-execute, malformed/unsupported rejected | GPT 5, GPT 6, GPT 11 | Firmware Engineer | Host tests for each outcome code | `NOT STARTED` |
| FW-08 | Simultaneous chamber behavior: independent incubator/brooder control within approved power/interlock policy; no cross-chamber auto-start; brooder requires explicit activation | GPT 8, GPT 11; criterion 3/4 | Firmware Engineer | Host tests per approved interlock policy | `NOT STARTED` |
| FW-09 | Brooder fan capability gating: no fan control/state until capability confirmed and mapped; no invented pin; legacy frozen images excluded | Owner decision; GPT follow-up | Firmware Engineer | Host tests/config gating review | `NOT STARTED` |

### 3.2 Protocol tests and fixtures

| ID | Required verification case | Trace | Owner | Evidence required | Status |
| --- | --- | --- | --- | --- | --- |
| PT-01 | Golden fixtures for every command/response (`SET_ACTUATOR`, `START_BROODER`, `STOP_BROODER`, `SET_BROODER_CONFIGURATION`, `SET_INCUBATOR_CONFIGURATION`, `REQUEST_STATUS`, results, telemetry, readiness, fault) | GPT 5, GPT 11 | Protocol Engineer | Fixtures under `docs/protocol/fixtures/` + runner results | `NOT STARTED` |
| PT-02 | Valid, invalid, truncated, oversized, and unsupported-version frames rejected explicitly; legacy text/JSON frames rejected, never silently parsed | GPT 5, GPT 11 | Protocol Engineer | Fixture manifest + expected error results | `NOT STARTED` |
| PT-03 | Sequence/duplicate handling: monotonic sequence, duplicate command/result does not re-execute, stale sequence rejected | GPT 5, GPT 11 | Protocol Engineer | Fixture tests across consumers | `NOT STARTED` |
| PT-04 | ACK-stage transitions: received/applied/rejected per contract; ACK never mapped to physical verification | GPT 6, GPT 11 | Protocol Engineer | State-transition fixture tests | `NOT STARTED` |
| PT-05 | Timeout vs rejected: `outcome_unknown` distinct from `rejected`, `invalid`, `expired`, `busy`, `applied`; retries reuse command identity/idempotency key | GPT 6, GPT 11 | Protocol Engineer | Fixture tests for each outcome | `NOT STARTED` |
| PT-06 | Missing fields show unknown; sensor freshness/validity representation explicit; no missing-to-false defaults | GPT 7, GPT 11 | Protocol Engineer | Golden missing-field fixtures + consumer results | `NOT STARTED` |
| PT-07 | Readiness requires complete valid status; empty/incomplete telemetry never qualifies as ready | GPT 7, GPT 11 | Protocol Engineer | Readiness fixtures | `NOT STARTED` |
| PT-08 | Stale/disconnect distinct from normal; freshness rules per contract; reconnect behavior defined | GPT 11; UI spec | Protocol Engineer | Fixture tests | `NOT STARTED` |
| PT-09 | Cross-language compatibility across Dart, ESP32, and Uno consumers on the same fixtures | GPT 11 | Protocol Engineer | Cross-language fixture report + SHA | `NOT STARTED` |

### 3.3 Flutter tests

| ID | Required verification case | Trace | Owner | Evidence required | Status |
| --- | --- | --- | --- | --- | --- |
| FL-01 | Missing fields render unknown, never OFF; no boolean default for absent actuators/turning | GPT 7, GPT 11 | Kat Frontend | Widget/unit test results | `NOT STARTED` |
| FL-02 | Readiness requires complete valid status; empty telemetry not ready | GPT 7, GPT 11 | Kat Frontend | Widget/unit test results | `NOT STARTED` |
| FL-03 | Commands show commanded/unverified until valid controller response; applied only on valid result | GPT 6, GPT 11 | Kat Frontend | Widget/state test results | `NOT STARTED` |
| FL-04 | Rejected vs outcome unknown distinct; timeout copy "Outcome unknown"; retry reuses command identity | GPT 6, GPT 11 | Kat Frontend | Widget/state test results | `NOT STARTED` |
| FL-05 | Brooder lifecycle confirmation required; no auto-start from day/hatch/completion/reset/boot; incubator/brooder independent states | GPT 8, GPT 11 | Kat Frontend | Widget/state test results | `NOT STARTED` |
| FL-06 | Stale/disconnect/fault do not masquerade as normal; simulator visibly distinct from hardware/cloud | GPT 11 | Kat Frontend | Widget tests incl. simulation labeling | `NOT STARTED` |
| FL-07 | Shared protocol fixtures consumed; unsupported/malformed frames rejected explicitly | GPT 11 | Kat Frontend | Fixture-driven Flutter tests | `NOT STARTED` |
| FL-08 | Authorization presentation: monitor read-only; owner-only controls; denied response leaves state unchanged; no operations/admin bypass; fan gated on capability; desired vs active config distinct | Owner decisions; RBAC reference; GPT follow-up | Kat Frontend | Widget/state tests | `NOT STARTED` |
| FL-09 | Replace `test/incubator_only_ui_test.dart` when brooder UI starts: both chambers represented correctly/independently; no simple deletion; accessibility audit retained | GPT follow-up; status report | Kat Frontend | Updated tests + K10 accessibility result | `NOT STARTED` |

### 3.4 Backend tests

| ID | Required verification case | Trace | Owner | Evidence required | Status |
| --- | --- | --- | --- | --- | --- |
| BE-01 | Fresh migration bootstrap from an empty database in order; resulting schema/RPCs reproducible without injected prerequisites (incl. `latest_reading`, `active_settings.session_id`, unique index/policy, 6-parameter `start_incubation` prerequisite) | GPT 10, GPT 11 | Backend Engineer | Disposable local DB run log, migration list, assertions | `NOT STARTED` |
| BE-02 | RLS/RPC authorization and batch isolation: farm owner only changes desired settings/initiates-stops lifecycle; monitor read-only/provisional; stranger/unverified/anonymous none; no global admin; D44 `operations` override removed/restricted via additive tested migration; audited maintenance path grants no farm authority | Owner decision 4; RBAC reference; GPT follow-up | Backend Engineer | SQL/RLS test results for each role/path | `NOT STARTED` |
| BE-03 | Device key auth and schema-version validation: `X-Device-Key` canonical, `X-Device-Token` explicit alias with deprecation, conflicting pair rejected; `sensor-ingest` schema 2; `device-settings` request/response versions documented and enforced | GPT 9, GPT 11 | Backend Engineer | Edge function tests + SQL auth tests | `NOT STARTED` |
| BE-04 | Sensor-ingest idempotency/replay rejection: direct test of `ingest_sensor_reading_v2`; nonce replay, wrong/inactive device link, wrong batch rejected; duplicate returns existing sample without duplicate row | GPT 11; status report | Backend Engineer | SQL integration test results | `NOT STARTED` |
| BE-05 | Settings auth/versioning/readback/audit: desired vs active version, per-batch override precedence, mandatory reason, audit trail; no settings path grants actuation | GPT 9, GPT 11 | Backend Engineer | SQL/Edge test results | `NOT STARTED` |
| BE-06 | `latest_reading` defined with freshness, batch scoping, and ACL; fallback path cannot silently lose freshness semantics | GPT 10, GPT 11 | Backend Engineer | SQL tests + function definition review | `NOT STARTED` |
| BE-07 | No accidental control-command route/cloud actuator queue: `device-settings` read-only; `bridge-sync` rejects control; draft `v2-start-stop` ignored and preserved | GPT 4, GPT 10 | Backend Engineer / Principal Architect | Route/audit test + review | `NOT STARTED` |
| BE-08 | Hosted TEST state verified separately when authorized (actual migration history/functions); production MAIN untouched | GPT 10; RBAC reference | Backend Engineer | Authorized inspection record; no secrets | `NOT STARTED` |

### 3.5 Build and integration

| ID | Required verification case | Trace | Owner | Evidence required | Status |
| --- | --- | --- | --- | --- | --- |
| BI-01 | Compile each chosen firmware target (candidate Uno, ESP32 v2 candidate); frozen legacy variants not modified | GPT 11; GPT 2 | Firmware Engineer / Protocol Engineer | Build logs, toolchain versions, SHA | `NOT STARTED` |
| BI-02 | Flutter analyzer and full test suite | GPT 11 | Kat Frontend | Analyzer/test output, SHA | `NOT STARTED` |
| BI-03 | ESP32 v2 native protocol tests | GPT 11; status report | Protocol Engineer | Test output, SHA | `NOT STARTED` |
| BI-04 | Backend unit and SQL integration suites | GPT 11 | Backend Engineer | Test output, SHA | `NOT STARTED` |
| BI-05 | Protocol fixtures executed across Dart/ESP32/Uno | GPT 11 | Protocol Engineer | Fixture report, SHA | `NOT STARTED` |
| BI-06 | Integration report: commands, outputs, environment, commit SHA, pass/fail, known deferrals | GPT 11 | Principal Architect / Safety/QA | Report linked to evidence | `NOT STARTED` |
| BI-07 | No command path enabled before protocol and safety implementation ready; Stage A mock code cannot reach hardware/backend writes | GPT follow-up; UI spec | Principal Architect / Safety/QA | Static review/test record | `NOT STARTED` |

## 4. Physical verification matrix

Overall physical status: **NOT STARTED** (per `docs/phase-1/PHYSICAL_AND_HARDWARE_CHECKLIST.md`, unchanged). Governing procedure is the checklist Part A (sections 1–9, IDs A1–I5) and Part B (sections 1–10). Every executed check must record **setup, expected result, observed result, actual value, evidence reference, tester, and date**. Stop conditions A9 apply immediately. No eggs, live heater operation, flashing, or production access is authorized by this matrix.

- **Approval rule:** Mary Charlyn Aguirre (owner-designated physical safety approval authority) must sign off independent over-temperature protection and heater-connected physical test acceptance, with date, evidence reference, and approval status. A qualified electrical/safety person signs power/mains/cutoff/load-switching items; the engineering owner signs power budget, thresholds, firmware acceptance, and any unknown limit (checklist I4). None of these signatures exist yet.
- **Evidence rule:** a controller ACK, software test, relay logic, or owner report is never physical evidence. Owner-reported brooder chamber and fan existence is context requiring inspection, not a passed check.

| ID | Checklist reference | Physical verification item | Acceptance evidence | Owner | Status |
| --- | --- | --- | --- | --- | --- |
| PH-01 | A1–A9, B1, Part B §1 | Evidence header; no eggs/animals; heater disconnected; qualified review; board/firmware identity and hashes; stop conditions applied | Completed pre-work gate record; identity/hash evidence; qualified approval | Safety/QA + Firmware Engineer | `NOT STARTED` |
| PH-02 | B2–B9 | Unpowered inspection: mains/power safety, relay module/coil supply, load/pin trace (incubator and brooder), DHT sensor/wiring, servo, UART/RTC/ESP32, continuity/shorts, humidifier containment | Dated photos/measurements; qualified sign-off | Safety/QA + Firmware Engineer | `NOT STARTED` |
| PH-03 | B4, E1, Part B §3/§5/§8 | Pin mapping and relay polarity for every channel; D5/D8/D9/D11 roles; brooder loads mapped; fan pin/relay/driver/polarity/airflow (`confirmed_present`/`confirmed_absent`/`unknown`) | Truth table and per-channel measurements; mapping record | Firmware Engineer + Safety/QA | `NOT STARTED` |
| PH-04 | A5, Part B §2/§5 | Load measurements and power budget: actual PSU/bulb/load nameplates, 12 V 2 A vs 25 W bulb conflict, peak current, separate supplies, common ground | Measured/nameplate values, engineering approval | Qualified electrical/safety person + engineering owner | `NOT STARTED` |
| PH-05 | C1–C6, H3 | Heater-disconnected/dummy power-up, boot/reset output state, no glitches/chatter, outputs OFF, repeated resets, no auto restart | Observation log with relay IN/load evidence | Safety/QA + qualified person | `NOT STARTED` |
| PH-06 | B5, D1–D4, Part B §4/§8 | Sensor identity (DHT11 vs DHT22), pull-up, placement, calibration vs reference, update rate, humidity response; brooder sensor if present | Reference comparison data; tolerance approval | Safety/QA + Firmware Engineer | `NOT STARTED` |
| PH-07 | E2–E6 | Dummy-load tests for bulb, fan, humidifier channels; buzzer; off-state/thermal behavior; ACK not counted as operation evidence | Channel-by-channel observations and measurements | Safety/QA + qualified person | `NOT STARTED` |
| PH-08 | F1–F4 | Servo/turner: supply/stall budget, clearance, boot homing, park vs turning, end stops/position feedback evidence | Mechanical/electrical observations; approved angle/travel | Safety/QA + qualified person | `NOT STARTED` |
| PH-09 | G1–G7 | ESP32/Uno identity, RTC/time source, UART electrical/protocol link (`lines > 0`), provisioning, bench-bridge fallback, TEST ingest correlation, network loss/recovery | Serial captures (secrets redacted), TEST comparison, clock status | Firmware Engineer + Protocol Engineer | `NOT STARTED` |
| PH-10 | H1, H2, H8 | DHT disconnect/invalid/out-of-range safe state and recovery: no heater/humidifier/fan ON from fault, no fabricated values, latched alarm recovery | Fault-injection observations with dummy loads | Safety/QA + Firmware Engineer | `NOT STARTED` |
| PH-11 | A6, H4, I4 | Independent over-temperature cutoff installed, inspected, tested independent of firmware; trip/reset recorded; Mary Charlyn Aguirre sign-off before heater-connected operation | Manufacturer data, test evidence, signed approval (date/evidence/status) | Qualified person + Mary Charlyn Aguirre | `NOT STARTED` |
| PH-12 | H5, checklist blockers | Watchdog/hang behavior: confirm presence/absence; approved hang recovery returns outputs safe OFF; absence recorded as gap, not pass | Source confirmation + approved induced-hang test if performed | Firmware Engineer + Safety/QA | `NOT STARTED` |
| PH-13 | H6, H7 | UART/ESP32 loss and cloud/auth failure fail-closed: local control safe, outputs unchanged, no invented timestamps/values, visible stale/unavailable, recovery | Test log with observation and secret redaction | Firmware Engineer + Backend Engineer | `NOT STARTED` |
| PH-14 | H9, Part B §8 | Brooder explicit activation: no energizing from incubation day, hatch, completion, reset, or boot; physical chamber inventory; independent brooder operation | Disconnected/dummy test evidence; inventory/photos | Safety/QA + Firmware Engineer | `NOT STARTED` |
| PH-15 | Part B §8, E1/E3-equivalent, A5 | Brooder fan identity/nameplate, driver/relay/pin mapping, polarity, power budget, airflow, and operation on approved dummy load; capability confirmed before firmware/UI control | Inventory, nameplate photos, measurements, approved mapping | Firmware Engineer + Safety/QA + qualified person | `NOT STARTED` |
| PH-16 | Power/interlock policy, H9, criteria 1–3 | Incubator and brooder operate independently, and simultaneously only where approved hardware/power/interlock policy permits; cross-chamber behavior observed | Documented test setup, observed independent/simultaneous results, approval | Safety/QA + qualified person | `NOT STARTED` |
| PH-17 | D–F, H, GPT 11 | Actual actuator response, chamber temperature stability, turning operation within mechanical limits, communication loss/recovery under approved setup (no invented tolerances) | Recorded observations/measurements against approved limits | Safety/QA + tester | `NOT STARTED` |
| PH-18 | I1–I5 | Evidence completeness; conflict closure; tester sign-off; Mary Charlyn Aguirre + qualified electrical/safety + engineering owner approvals; final disposition | Signed checklist; closed conflict table; disposition | Safety/QA + named approvers | `NOT STARTED` |

## 5. GPT ten acceptance criteria

Current status reflects the Phase 1 report (2026-12-29) mapped to this matrix's vocabulary. None are `PASS`.

| # | Acceptance criterion | Current status (Phase 1 basis) | Exit evidence required | Owner(s) | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | Incubator works independently | `NOT VERIFIED` — no physical test; called-final v20 forces heater ON on DHT failure | Safe canonical firmware host/safety tests; independent incubator physical tests (PH-02, PH-05–PH-07, PH-10, PH-17) with heater disconnected then approved heater-connected sign-off | Firmware Engineer + Safety/QA + Mary | `NOT VERIFIED` |
| 2 | Brooder works independently | `NOT VERIFIED` — owner reports hardware exists; legacy sketches conflict; newer firmware has no brooder; no physical evidence | Protocol/firmware lifecycle tests; brooder physical inventory, mapping, explicit activation, independent operation (PH-14, PH-16) | Firmware Engineer + Safety/QA | `NOT VERIFIED` |
| 3 | Both can operate simultaneously when appropriate | `NOT VERIFIED` — power budget/interlock unresolved; legacy sketches differ | Approved power/interlock policy; FW-08 host tests; PH-04, PH-16 physical evidence | Firmware Engineer + qualified person | `NOT VERIFIED` |
| 4 | Brooder requires explicit operator activation | `FAIL` (Phase 1: NOT MET) — Combined starts automatically; legacy Uno explicit; v20/advanced no brooder; Flutter hidden | Canonical firmware host tests (FW-08/09), UI confirmation tests (FL-05), PH-14 physical verification, no auto-start from any trigger | Firmware Engineer + Kat Frontend + Safety/QA | `FAIL` |
| 5 | Brooder fan has confirmed physical mapping, if installed | `NOT VERIFIED` — owner reports dedicated fan exists; pin/relay mapping, polarity, ratings unverified; no `brooderFan` in code | PH-15 mapping/nameplate/dummy-load evidence; firmware capability confirmation; UI capability-gating tests (FW-09, FL-08) | Firmware Engineer + Safety/QA | `NOT VERIFIED` |
| 6 | Frontend commands match firmware commands | `FAIL` (Phase 1: NOT MET) — four incompatible dialects; no handler for six commands | Approved protocol v1 + fixtures (PT-01..09), cross-language tests, FW-07, FL-03/04/07, integration report BI-05/06 | Protocol Engineer + Kat Frontend + Firmware Engineer | `FAIL` |
| 7 | ACKs are not confused with physical verification | `FAIL` (Phase 1: NOT MET/PARTIAL) — ACK shown confirmed, timeout ERR, absent actuators OFF | PT-04/05/06, FL-01/03/04/06, FW-07 tests; no "physically verified" display without independent feedback; PH rows remain separate evidence | Protocol Engineer + Kat Frontend + Safety/QA | `FAIL` |
| 8 | Sensor failures produce defined safe behavior | `FAIL` (Phase 1: NOT MET) — v20 and advanced override force heater ON on DHT failure; no independent cutoff | Approved SAFETY_REQUIREMENTS; FW-01/03/04 host tests; PH-10 fault injection; PH-11 independent cutoff + Mary sign-off | Firmware Engineer + Safety/QA + Mary | `FAIL` |
| 9 | All software integration tests pass | `NOT VERIFIED` — Phase 1 ran no tests; existing tests incomplete and unexecuted | Section 3 all `PASS`; BI-06 integration report with commands, outputs, commit SHA; criterion 9 evidence | Principal Architect + all layer owners | `NOT VERIFIED` |
| 10 | Physical tests are separately documented and passed | `NOT STARTED` — checklist published; nothing executed | Section 4 all required rows `PASS`; PH-18 signed checklist incl. Mary Charlyn Aguirre approval; no critical hazard open | Safety/QA + Mary Charlyn Aguirre + qualified person | `NOT STARTED` |

## 6. Open blockers and traceability

- **Physical facts unverified:** board/firmware identity, pin mapping and relay polarity, DHT11/DHT22 identity, D5/D8/D9/D11 roles, servo park/turn angles, UART/RTC wiring and `lines=0`, power budget, independent over-temperature cutoff, brooder chamber and fan mapping. Owner: Firmware Engineer + Safety/QA + qualified person; blocks G4/G5 and hardware control, not contract/fixture work.
- **Authorization conflict:** D44 `operations` admin override conflicts with farm-owner-only policy. Owner: Backend Engineer + Principal Architect; must be reconciled with an additive, tested server-side migration before settings/lifecycle controls are accepted.
- **Backend source gaps:** `latest_reading` undefined in repo, missing migration prerequisites, non-self-contained chain, hosted TEST state unverified, production MAIN untouched. Owner: Backend Engineer; tracked in BE-01, BE-06, BE-08.
- **Protocol/contract approval:** PROTOCOL_V1 and fixtures are not yet approved or executable; no cloud actuator command queue in this increment; draft `v2-start-stop` preserved as reference only. Owner: Protocol Engineer + Principal Architect.
- **Unspecified safety parameters:** temperature thresholds, hysteresis, recovery intervals, and trip points require approved engineering/safety definition and physical measurement; agents must not invent them. Owner: Firmware Engineer + Safety/QA + Mary Charlyn Aguirre.
- **UI dependencies:** Stage A mock work may proceed; Stage B is blocked on approved protocol + safety implementation + authorization; brooder fan control is blocked on capability/mapping confirmation. Owner: Kat Frontend.
- **Traceability rule:** every status change references the requirement ID above, the evidence artifact, commit/tree SHA (software) or checklist row (physical), and the responsible owner. Gate status is reviewed by Safety/QA and the Principal Architect; no owner or agent can self-declare `PASS` without the required evidence.
