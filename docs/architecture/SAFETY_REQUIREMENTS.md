# SmartHatch Safety Requirements

- **Status:** Phase 2 contract draft input; not approved; no implementation or physical test authorized
- **Date:** 2026-12-29
- **Branch:** `phase-2/safety-contract-and-protocol-v1` (based on `main` snapshot `f59a9ac`)
- **Applies to:** Arduino Uno local controller, ESP32 bridge, Supabase backend, Flutter app, and the incubator/brooder installation
- **Physical safety approval authority:** Mary Charlyn Aguirre (owner-designated); sign-off **pending**
- **Physical verification status:** **NOT STARTED** — see `docs/phase-1/PHYSICAL_AND_HARDWARE_CHECKLIST.md`
- **Related drafts:** `docs/architecture/HARDWARE_MAP.md`, `docs/architecture/CONTROL_AUTHORITY.md`, `docs/phase-1/OWNER_DECISIONS_2026-12-29.md`

This document defines required safety behavior and acceptance gates. It does not claim any checklist item, test, protective device, wiring fact, or sign-off is complete. Existing firmware source constants are unverified implementation artifacts, not approved operating limits.

## 1. Scope and normative language

1.1 **MUST**, **MUST NOT**, **SHOULD**, and **MAY** are normative: MUST/MUST NOT are mandatory for acceptance; SHOULD is required unless a documented, approved exception exists; MAY is optional.

1.2 These requirements cover sensor faults, boot/reset, MCU hang, hardware protection, actuator faults, clock/configuration/communication loss, brooder lifecycle, turning limits, and separate software/physical acceptance gates. Protocol message shapes live in the protocol contract; physical wiring facts live in `HARDWARE_MAP.md` and checklist evidence.

1.3 Where a requirement depends on a physical fact, threshold, timing, polarity, or rating that is not yet approved and evidenced, this document marks it **TBD** (`TBD-xx`). A TBD is an open blocking parameter: no implementation may silently substitute a value, and no acceptance claim may treat an assumed value as approved.

1.4 All operational thresholds, plausible sensor bounds, stability intervals, retry counts, debounce times, and recovery durations are **TBD** and require engineering/owner approval plus checklist evidence. Numbers found in historical sketches (`arduino-v20-stable`, `SmartHatch_Uno`, `SmartHatch_Combined`) or the candidate `arduino-smarthatch` source are historical/source-only and MUST NOT be treated as approved safety values.

1.5 Relationship to the physical checklist: the checklist defines how evidence is obtained (sections 1–9, IDs A1–H9, I1–I5). This document defines what behavior and gates are required. Checklist overall status is **NOT STARTED**; passing software tests cannot close a physical checklist item.

## 2. Authority and local-control principle

2.1 **Local safety authority:** the Uno MUST own the real-time control loop, safety interlocks, actuator decisions, turning schedule execution, and local command validation. Local temperature control and safe shutdown MUST continue without ESP32, Wi-Fi, Supabase, or Flutter connectivity.

2.2 **ESP32 role:** the ESP32 is a bridge for telemetry forwarding, settings retrieval, and time/configuration relay only. It MUST NOT be able to energize an actuator directly, and in this increment it MUST NOT receive or execute cloud-dispatched actuator commands.

2.3 **Cloud role:** Supabase stores identity, batch data, desired settings, telemetry, and audit history. Cloud settings are desired configuration only; the Uno validates them and remains the runtime safety authority. No cloud actuator command queue exists in this increment (`supabase/drafts/v2-start-stop/` is out of scope and MUST NOT be activated).

2.4 **Flutter role:** the app displays monitoring and may request authorized local/lifecycle actions only as defined by the protocol contract. App state, command ACKs, timestamps, and simulator output MUST NOT be represented as physically verified actuator operation.

2.5 **Candidates vs historical code:** `arduino-smarthatch` is the candidate Uno baseline after removal of unsafe bench/force-ON behavior; `esp32-smarthatch-v2` is the candidate ESP32 bridge baseline subject to review. `arduino-v20-stable`, `SmartHatch_Uno`, `SmartHatch_Combined`, and `esp32-smarthatch.ino` are historical references only and MUST NOT be treated as safe operational images.

2.6 **Command classes are not equivalent:** `SET_ACTUATOR` is immediate local control; `START_BROODER`/`STOP_BROODER` are lifecycle transitions; configuration updates are versioned configuration operations; `REQUEST_STATUS` is read-only. Each requires distinct validation, authorization, and acknowledgement rules and MUST NOT be treated as interchangeable.

2.7 **STOP_BROODER is not system emergency stop:** stopping a brooder lifecycle MUST NOT be presented as a whole-system emergency stop. A separate fault safety response and local physical means of de-energizing the heater are required; whether emergency stop is hardware-only or also a local command is an open safety decision.

## 3. Fault and state model

The Uno MUST represent sensor state as `valid`, `invalid`, `stale`, or `missing` (out-of-range or implausible readings are classified as `invalid` with explicit fault/reason detail, not as a numeric value with implied trust) and actuator/readiness state as explicit `on`, `off`, or `unknown` / `ready`, `not_ready`, `degraded`, or `fault`. Missing or unknown data MUST NOT default to `off` or `ready` in firmware, protocol, or UI.

| Condition / fault | Required safety behavior | Open parameters |
| --- | --- | --- |
| Sensor invalid or read failure | Mark reading invalid; heater MUST be commanded OFF and MUST NOT be forced ON; raise visible fault; publish no fabricated numeric reading. | Retry/debounce count, fault code mapping (`TBD`). |
| Sensor missing | Treat as invalid; heater OFF; explicit missing state; block readiness and heating. | Detection method/time (`TBD`). |
| Sensor stale | Once reading age exceeds TBD, mark stale; heater OFF; no stale value used for control or display as live. | Max sample age, freshness/stale thresholds (`TBD-01`). |
| Sensor out-of-range | Values outside approved plausible range are invalid/implausible; heater OFF; alarm; no control use. | Plausible temperature/humidity bounds per chamber (`TBD-02`). |
| Sensor implausible | Reject readings failing approved plausibility checks (e.g., impossible change rate or cross-sensor inconsistency); heater OFF; no automatic heat resume. | Plausibility rules and windows (`TBD-02`). |
| Boot / reset / power loss | Outputs remain in defined inactive safe state from power-up through initialization; no boot glitch; heater/humidifiers/brooder MUST NOT energize automatically; no heating until readiness conditions pass and approved resume policy applies. | Boot resume vs require explicit acknowledge (`TBD-04`); normal startup readiness criteria (`TBD`). |
| MCU hang / brownout / watchdog | Any watchdog/reset recovery MUST return outputs to safe inactive state before control; if no watchdog exists, record as gap and do not claim hang protection; independent hardware cutoff remains required. | Watchdog interval/behavior approval (`TBD`). |
| Independent over-temperature protection | Hardware cutoff independent of Uno/ESP32 firmware MUST remove heater power on over-temperature even if MCU hangs or primary sensor fails; trip/reset values and device must be documented and approved. | Device, trip/reset limits, test method (`TBD-08`). |
| Heater stuck / runaway | Firmware MUST NOT rely on relay command as proof of heater state (no physical feedback exists today). Fault detection, local alarm, and independent cutoff are required; loss of sensor must de-energize heater command. | Detection means and response policy (`TBD-08`; checklist H4). |
| Relay / actuator unknown state | Report `commanded_state` separately from `reported_state`; unknown MUST remain unknown. No physical actuator feedback is verified, so UI MUST NOT claim physical verification. | Feedback hardware/policy (`TBD`). |
| Clock / RTC loss or invalid | Mark clock invalid/stale; MUST NOT fabricate time; MUST NOT trigger date/slot-based turning or lifecycle events on invalid time; report explicit clock fault. | Turning safe state/park policy and clock recovery (`TBD-11`; checklist G2). |
| Configuration invalid or stale | Reject invalid/out-of-policy configuration; apply atomically only after validation; do not silently merge partial data or defaults; unknown config MUST block readiness. | Last-known-good fallback and staleness limit (`TBD-10`). |
| Communication loss (UART / Wi-Fi / cloud) | Local control and safety MUST be unchanged by link loss; no actuator toggles; ESP32 queues/retries without invented timestamps; visible stale/offline status; recovery does not bypass safety. | Heartbeat/timeout and recovery policy (`TBD`; checklist G7/H6/H7). |
| Brooder + incubator simultaneous operation | Independent lifecycles; brooder MUST require explicit operator activation; simultaneous operation allowed only when verified hardware, power budget, and interlock policy permit. | Shared-supply/interlock policy (`TBD-07`). |
| Servo / turning limitations | Respect approved mechanical travel and no-feedback limitation; no turn without valid time/schedule and readiness; stalled/capped movement enters fault, not blind retry. | Approved angles/travel, current limit, feedback need (`TBD-09`; checklist F1–F4). |
| No-automatic-start rule | No heater, humidifier, fan, brooder, or turning schedule may start automatically from boot, reset, completion, hatch/day calculation, or communication recovery without the approved activation/recovery conditions. | Normal incubator resume policy (`TBD-04`, `TBD-06`). |

### 3.1 Safe-state principles

3.1.1 Invalid, missing, stale, out-of-range, or implausible temperature MUST NEVER force the heater ON. A heater MUST only be energized from a valid, fresh, plausible temperature within an approved control policy.

3.1.2 On a temperature-sensor fault, the heater MUST be commanded OFF and MUST NOT automatically resume heating until valid readings have been stable for an approved interval and any required operator reset/acknowledgement has occurred. The stability interval, validation window, and acknowledgement requirement are **TBD** (`TBD-03`, `TBD-04`).

3.1.3 Fault behavior MUST be specified separately for each actuator (humidifier, fans, buzzer, servo/turning, brooder heater/humidifier/fan). Do not assume every actuator turns OFF in every fault. Where policy is open, the unapproved actuator MUST default to a non-energized/known-safe state and the open policy MUST be recorded as TBD.

3.1.4 Independent hardware over-temperature protection MUST remain effective if the Uno hangs, resets, loses power, or its primary sensor fails. Firmware temperature control is not an independent protective layer.

3.1.5 **No bench force-ON in operational images:** `FAULT_KEEP_BULB_HUMIDIFIER_ON`, `FORCE_HUMIDIFIER_FAN_ON`, and any equivalent force-ON/override path MUST be removed or impossible in any image that can be connected to real loads. A compile-time bench mode is permitted only with the heater physically disconnected/isolated, documented setup, and a design that makes accidental heater energization impossible; a software flag alone is not proof of isolation.

3.1.6 V20 boot behavior (humidifier ON at boot, DHT-failure bulb ON) and boot-time output glitches are prohibited. Boot must drive outputs inactive before configuring them as outputs, once polarity is physically verified (`TBD-12`).

## 4. Boot, reset, and output initialization

4.1 On power-up, reset, brownout, or watchdog restart, every heater/humidifier/fan/brooder relay MUST remain in its documented inactive (de-energized) state. The firmware MUST write the verified inactive logic level before setting pins to `OUTPUT`, and hardware MUST keep outputs inactive while the MCU is unpowered, in reset, or high-impedance.

4.2 Relay polarity (active-LOW assumed in source) and the inactive logic level are **unverified** (`TBD-12`; checklist B3, E1, C3). Firmware MUST NOT treat the source assumption as physical proof; polarity/configuration must match physically verified hardware.

4.3 At boot, the buzzer SHOULD be silent until a defined fault/notification condition, and the servo MUST NOT sweep outside approved travel (approved park position is `TBD-09`; checklist F2).

4.4 After boot/initialization the controller MUST remain `not_ready` until: firmware/protocol identity valid; required sensor readings valid/fresh; configuration valid; safety initialization complete; no blocking latched fault; and any approved clock/turning requirement satisfied. Empty or partial telemetry MUST NOT qualify as ready; readiness is evaluated per chamber so an unavailable brooder does not automatically make a safe incubator unavailable unless a verified shared constraint requires it.

4.5 The same safe initialization applies after every reset cause, including brownout, watchdog, software reset, and command-triggered restart. Recovery must not rely on RAM state surviving reset; durable state must be validated before any actuator is allowed to energize.

## 5. Fault latching, visibility, and recovery framework

5.1 Faults MUST be explicit, reportable, and operator-visible locally (LCD and/or local alarm per approved hardware) and in telemetry where the link is available. Each fault SHOULD have a stable fault code, severity, chamber (incubator/brooder), and timestamp/time-source status.

5.2 Safety-critical faults (sensor fault blocking heating, over-temperature, invalid configuration, actuator/turning fault) MUST latch until an approved clear condition occurs. Clearing MUST NOT happen merely because a single reading returns or because the link reconnects.

5.3 Recovery requires, at minimum: fault cause removed; valid/fresh/plausible readings maintained for the approved stability interval (`TBD-03`); and explicit operator acknowledgement/reset where required (`TBD-04`). Whether reset is local-only, command-authorized, or both is an open safety decision; normal boot/resume behavior is also `TBD-04`.

5.4 Fault events and acknowledgements MUST be auditable (local log and/or cloud audit where connected), and MUST NOT contain secrets or be silently overwritten. Loss of connectivity MUST NOT erase a latched fault or suppress local alarm behavior.

5.5 A latched fault MUST be visible as a distinct state (not merely as `off` or `not_ready`), and clearing it MUST be a recorded event. The UI/protocol MUST distinguish `rejected`, `invalid`, `expired`, `busy`, `outcome_unknown`, and `applied`; a timeout MUST NOT be displayed as a definitive failure or as OFF.

5.6 Operator acknowledgement is not proof that the underlying physical hazard is gone. Recovery logic MUST re-validate live readings and safety conditions after acknowledgement before restoring automatic control, and any remote acknowledgement is an application-layer request only, never a substitute for local safety authority.

## 6. Brooder safety requirements

6.1 The brooder is an intended product capability (owner-reported chamber and dedicated fan exist), but physical mapping/ratings remain unverified. Brooder activation MUST be an explicit operator action (`START_BROODER`/local equivalent) with confirmation and authorization per the authorization contract; it MUST NOT start automatically from hatch date, incubation day, batch completion, reset, boot, or configuration load.

6.2 Incubator and brooder lifecycles MUST be independent states. A brooder fault or unavailability SHOULD NOT automatically stop a safe incubator, and vice versa, unless a verified shared hardware/power constraint requires a joint interlock (`TBD-07`).

6.3 Simultaneous operation MUST be permitted only where separate hardware, verified power capacity, and approved interlock policy allow it. Until the power budget and interlock policy are verified, simultaneous operation is NOT approved for real loads.

6.4 Brooder temperature/humidity faults MUST follow the same principles as the incubator: invalid/missing/stale/implausible readings MUST NOT force a brooder heater ON, and brooder heater/humidifier/fan safe states must be defined separately (`TBD-05`).

6.5 Brooder fan control MUST be implemented only after its physical mapping, driver/relay channel, polarity, ratings, and airflow/operation are confirmed. No firmware pin is assigned to the brooder fan in this contract (`TBD-07`; `HARDWARE_MAP.md`; checklist section 8, H9).

6.6 If the brooder is physically absent or not yet mapped, brooder checks and features MUST be marked unavailable/N/A with evidence rather than simulated as working hardware. Owner-reported existence authorizes design work only, not energized control.

## 7. Safety acceptance gates and required evidence

| Gate | Required before proceeding | Not satisfied by |
| --- | --- | --- |
| **G0 — Pre-Phase 2 contract** (this branch) | Safety requirements defined; open parameters explicitly TBD; authority named; candidates vs historical identified; no claim of test/sign-off. | Planning text, source inspection, or owner report alone. |
| **G1 — Pre-Phase 3 implementation** | This contract and protocol/authorization contracts approved; canonical Uno baseline explicitly identified; unsafe bench/fault overrides removed or disabled in operational builds; host-side test plan/fixtures defined; no path can energize hardware from simulator/tests. | Unreviewed branches, unimplemented fixtures, or software flags claimed as isolation. |
| **G2 — Pre-heater-connected operation / physical acceptance** | Software regression tests pass for the exact firmware image; physical checklist evidence supports wiring, polarity, boot/reset, sensor faults, independent cutoff, load/power budget, and recovery; qualified electrical/safety review complete; Mary Charlyn Aguirre's recorded approval for independent over-temperature protection and heater-connected physical tests present; no open critical hazard. | Software tests alone, command ACKs, README claims, or historical bench operation. |

7.1 **Approval record requirements:** Mary Charlyn Aguirre's approval MUST be recorded with approver name/role, date, approval status, scope (independent over-temperature protection and/or heater-connected physical test), evidence references (checklist IDs, test logs, firmware image/hash, wiring photos/measurements), any conditions or limitations, and signature/record link. Engineering owners remain responsible for design, evidence, and test documentation; her signature does not replace the qualified electrical/safety sign-off.

7.2 **Separation from software verification:** firmware host tests, protocol fixtures, Flutter/backend tests, and compilation prove software logic only. They MUST NOT be presented as physical verification of relays, heaters, polarity, or independent protection. Checklist sections 1–9 and sign-off I1–I5 must be completed and passed separately.

7.3 **Evidence retention:** firmware image hash/source commit, test commands and outputs, checklist evidence references, wiring/rating records, and approval records MUST be retained so an acceptance decision can be reproduced. A later firmware change invalidates prior evidence for the changed image until the affected checks are repeated.

7.4 **Prohibited shortcuts:** No checklist PASS may be inferred from source review, simulator behavior, relay logic, a README statement, or a command ACK. No real heater test may be improvised; checklist A3/A6/I4 and the stop conditions govern any powered procedure.

## 8. Open safety decisions and physical evidence traceability

| ID | Open parameter / decision | Required approval & evidence |
| --- | --- | --- |
| TBD-01 | Sensor freshness/stale timeout and sampling rate | Engineering + owner approval; checklist D3/G3; host tests for stale boundary. |
| TBD-02 | Plausible temperature/humidity ranges and implausibility rules per chamber | Engineering approval; sensor calibration/placement checklist D2/D4; fault tests H1/H2. |
| TBD-03 | Valid-reading stability interval before recovery | Engineering + owner approval; host tests; checklist H8. |
| TBD-04 | Reset/acknowledgement requirement and normal boot resume policy | Owner + engineering approval; host tests; checklist H3/H8. |
| TBD-05 | Humidifier/fan/buzzer fault states per chamber | Engineering approval; checklist E3–E5/H1. |
| TBD-06 | Brooder fault/recovery policy and explicit activation UX/authority | Owner approval; checklist H9 and section 8 physical inspection. |
| TBD-07 | Brooder fan pin/driver; simultaneous-operation interlock and power policy | Physical inspection + qualified electrical review; owner approval; checklist A5/B4/B6/section 8. |
| TBD-08 | Independent over-temperature device, trip/reset limits, heater-stuck detection | Manufacturer data + qualified electrical review + Mary Charlyn Aguirre approval; checklist A6/H4/I4. |
| TBD-09 | Servo approved travel/park, supply/stall current, feedback or turn-completion evidence | Qualified electrical review + engineering approval; checklist F1–F4/B6. |
| TBD-10 | Configuration validation rules, fallback to last-known-good, and staleness limit | Engineering approval; host tests; configuration contract. |
| TBD-11 | Clock-invalid turning behavior and valid-time source/recovery | Engineering approval; checklist G2; host tests. |
| TBD-12 | Relay/buzzer polarity, inactive levels, power-off/high-Z behavior, boot glitch proof | Physical measurement + qualified electrical review; checklist B3/C3/C4/E1/H3. |

**Checklist cross-reference (all NOT STARTED):**

- **Pre-work/identity/safety:** A1–A9 (evidence header, no eggs/heater, qualified review, power budget, independent cutoff, firmware identity, conflict freeze, stop conditions).
- **Unpowered inspection:** B1–B9 (isolation, PSU/mains, relay polarity/ratings, pin/load tracing, DHT type, servo, UART/RTC divider/levels, continuity, humidifier dry inspection).
- **Power-up with heater disconnected:** C1–C6 (safe dummy setup, rails, boot/reset relay state, v20 humidifier boot check, load rails, repeated reset/switching).
- **Sensor/actuator/turning:** D1–D4, E1–E6, F1–F4 (calibrated reference, humidity response, channel mapping/polarity, dummy load tests, buzzer, relay off-state, servo homing/limits/feedback).
- **Bridge/cloud:** G1–G7 (flashed identity, RTC, UART electrical/link incl. `lines=0`, bench fallback, provisioning without secrets, TEST ingest correlation, network loss).
- **Fault injection/recovery:** H1–H9 (DHT failure, invalid reading, reset/power loss, independent cutoff, watchdog/hang, UART/ESP32 loss, cloud/auth fail-closed, recovery, brooder explicit activation).
- **Sign-off:** I1–I5 (complete evidence, conflict disposition, tester sign-off, Mary Charlyn Aguirre + qualified electrical + engineering approvals, disposition).

**Phase 1 hazard traceability:** v20 DHT failure forces D10 bulb ON despite OFF banner (A8, C4, H1); advanced bench overrides force bulb/humidifier/fan ON (A8, H1); v20 D6 humidifier ON at boot and relay boot glitches (C3, C4, H3); brooder auto-start in legacy `SmartHatch_Combined` (H9); relay/buzzer polarity conflicts (B3, E1, E5); DHT11 vs DHT22 and unknown D5/D8/D9/D11 loads (B4, B5, D1); 12 V 2 A vs 25 W bulbs (A5, B2); servo park vs turning and no position feedback (F2–F4); ESP32 v2 source-only/not flashed and UART `lines=0` (A7, G1, G3); no watchdog and no independent cutoff (A6, H4, H5, I4); unknown brooder fan mapping (section 8, H9).

**No statement in this document records a completed check, passing test, installed protection, or approval. Physical verification remains NOT STARTED and heater-connected operation remains prohibited until Gate G2 is satisfied.**
