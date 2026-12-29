# SmartHatch Control Authority Contract (v1 draft)

- **Status:** Phase 2 contract draft for review; not implemented and not safety acceptance.
- **Date:** 2026-12-29
- **Branch:** `phase-2/safety-contract-and-protocol-v1`
- **Scope:** Control, transport, lifecycle, and failure authority boundaries for the incubator and brooder system.
- **Companion contracts:** `AUTHORIZATION_MATRIX.md`, `CONFIGURATION_AUTHORITY.md`, `docs/protocol/PROTOCOL_V1.md` (parallel Phase 2 deliverable), and `SAFETY_REQUIREMENTS.md` / `HARDWARE_MAP.md` (parallel Phase 2 deliverables). Where this document names a threshold, safe state, or pin that is not settled, it is marked **TBD** and must be supplied by those evidence-based documents.
- **Evidence basis:** Phase 1 status report, owner decisions of 2026-12-29, GPT responses, RBAC reference, and read-only inspection of the repository snapshot (`f59a9ac`). No hosted database, hardware, serial port, cloud, or deployment was inspected or changed for this draft. TEST-only planning applies; production MAIN remains untouched and hosted deployment claims conflict and require separate verification.

## 1. Authority principle

Real-time safety and control authority is **local to the Uno**. The ESP32 is a network, time, settings, and telemetry bridge. Flutter is the operator and monitoring interface. Supabase is the system of record for identity, batch records, desired settings, audit, and telemetry. No cloud-dispatched actuator command exists in v1, and loss of cloud, Wi-Fi, or the ESP32 link must never stop local control or local safety behavior.

Command receipt, an ACK, or a cloud status field never proves physical actuator state. There is no actuator position/current feedback in current hardware evidence, so physical verification is not displayed or claimed.

## 2. Component responsibilities and non-responsibilities

| Component | Owns / is responsible for | Does not own / must not be relied on for |
| --- | --- | --- |
| **Arduino Uno (local controller)** | Local sensor reading, real-time temperature/humidity control loop, safety interlocks and fault latching, actuator drive (incubator; brooder where wired and confirmed), turning schedule/servo limits, local command validation/execution, local configuration validation and durable last-known-good storage | Network connectivity, cloud identity/records, user authorization, rendering UI, timezone/SNTP, accepting unvalidated cloud configuration, forcing outputs ON on sensor fault |
| **ESP32 (bridge)** | Wi-Fi/TLS connectivity, SNTP/clock distribution to Uno, device provisioning, `device-settings` polling and caching, `sensor-ingest` telemetry upload, framed UART relay to Uno | Real-time thermostat/safety decisions, actuator command origination, being required for local control to continue, storing the only copy of active configuration, acting as a user or farm owner |
| **Flutter app (operator UI)** | Verified sign-in experience, cloud monitoring, owner settings/lifecycle requests, honest display of desired/reported/unknown/stale/fault states, desktop Hardware Console diagnostics | Being the safety authority, direct hidden/UI-only authorization, promising Android direct USB serial control, treating ACKs or missing fields as confirmed OFF, mixing simulator data with hardware |
| **Supabase (backend)** | Account identity and verification, per-batch ownership/monitor access, batch records and results, desired incubator settings and audit, device identity hashes, telemetry ingestion, preset catalog | Runtime thermostat control, sending actuator commands, overriding physical safety limits, issuing configuration in a way the Uno must accept without validation, storing plaintext device keys or secrets in logs |
| **Physical controls and safety hardware** | Independent over-temperature cutoff (required before heater-connected operation), relay/driver actuation, power distribution, fuses/isolation | Being implied by software pins/constants; being accepted without physical verification and named sign-off |
| **Brooder chamber and dedicated fan** | Owner-reported physical existence (2026-12-29) | Confirmed pin/relay mapping, electrical ratings, polarity, airflow, or safe thresholds — all remain **unverified** |

### System diagram (text)

```text
Sensors / relays / servo / safety cutoff
              |
        [ Arduino Uno ]  <-- local control + safety authority (no network dependency)
              |
     UART 9600 8N1 (defined inter-controller link)
              |
          [ ESP32 ]  <-- network/time/settings/telemetry bridge
           /      \
   USB 115200     Wi-Fi + TLS
 (provision/diag)   |
                    v
        [ Supabase: identity, batches, desired settings,
          audit, telemetry, presets ]   (desired config only; no command queue)
                    ^
                    | cloud reads / owner requests
             [ Flutter app ]  -- operator/monitoring interface
                    |
       desktop-only USB 9600 Hardware Console (diagnostics/bench)
```

## 3. Real-time authority and fail-independent behavior

### 3.1 Real-time control authority

- The Uno decides and drives all real-time heating, humidification, circulation, and turning behavior locally from its own sensor readings and locally active configuration.
- Loss of Wi-Fi, Supabase, the ESP32, or the ESP32–Uno UART link must not stop local control or safety interlocks. The Uno must continue operating on its locally validated active configuration and last-known-good values.
- The Uno may refuse to enter an active/ready state if it has no valid configuration or no valid time/start reference for time-dependent behavior; it must never silently invent defaults to appear ready. Exact not-ready/fault states belong to `SAFETY_REQUIREMENTS.md`.
- Invalid, missing, stale, or implausible sensor input must never force a heater or other actuator ON. A sensor fault must drive the defined safe state, raise an explicit fault, and prevent automatic heating recovery until defined recovery conditions are met.
- No `FAULT_KEEP_*`, `FORCE_*_ON`, or bench force-ON path may exist in any image that can be connected to a real heater or live eggs. The current `arduino-smarthatch` snapshot still contains `FAULT_KEEP_BULB_HUMIDIFIER_ON=true`, `FORCE_HUMIDIFIER_FAN_ON=true`, and `HUMIDIFIER1_ENABLED=true`; those are unsafe candidate-baseline defects to remove, not authority policy. A compile-time bench mode is acceptable only when the heater is physically disconnected or an approved isolated load is used and the setup is documented.

### 3.2 Boot and reset responsibility

- Outputs must be driven to their verified inactive level before being configured as outputs; relay polarity and inactive levels must be confirmed from physical evidence, not assumed from firmware constants.
- On boot, reset, brownout, or power restoration the Uno enters a safe initialized state with outputs inactive. It must not auto-start incubation heating, auto-start the brooder, resume a previous heater-on state blindly, or energize outputs from a legacy default profile.
- Configuration and turning state restore from durable last-known-good storage only after validation; if validation fails, enter a defined not-ready/fault state rather than silent defaults.
- The ESP32 may reset or brown out without changing Uno local control. An Uno reset must be locally safe regardless of ESP32 state.

### 3.3 Safety interlocks and thresholds

- Physical safety limits, relay polarity/inactive states, over-temperature response, fault latch/recovery, sensor fault windows, and hysteresis are engineering/safety limits enforced locally and are not cloud-overridable. Numeric thresholds not already established are **TBD** and must be recorded once in `SAFETY_REQUIREMENTS.md`, not invented here.
- Independent over-temperature protection must remain effective if the Uno hangs or its sensor fails. Mary Charlyn Aguirre is the owner-designated sign-off authority for independent over-temperature protection and heater-connected physical verification; her sign-off is pending and required before heater-connected operation.
- Brooder fault responses must be defined separately from incubator fault responses; do not assume every actuator is OFF in every fault condition.

### 3.4 Command execution, telemetry, time, configuration, and maintenance authority

| Area | Authority and boundary |
| --- | --- |
| **Command execution** | Only the Uno executes actuator/lifecycle commands, after local validation. Commands may originate from an authorized local operator channel (desktop/diagnostic) subject to the v1 contract and owner authorization. Cloud/Flutter does not dispatch actuator commands in v1. `STOP_BROODER` is a brooder lifecycle stop, not a system emergency stop. |
| **Telemetry** | Uno produces local sensor/actuator/turning/fault status; ESP32 forwards samples with stable sample IDs, timestamps, clock status, and firmware version; Supabase stores/classifies them; Flutter presents them as reported/cloud data, separate from simulator data. Missing values are `unknown`, never OFF. |
| **Time / clock** | ESP32 obtains SNTP and maintains DS1307; it sends `RTC`/`RTCERR` to Uno. Time-dependent turning/day logic uses valid time and the batch Day-1 start reference; on missing/unsynced/error clock the Uno must not fabricate time or trigger scheduled turning. Upload timestamps require a trusted clock; otherwise `clock_status` is `unsynced`/`unknown` and `measured_at` is not fabricated. Exact skew rules remain **TBD**. |
| **Configuration** | Supabase holds desired/authorized settings and audit; ESP32 caches the latest validated copy/version; Uno validates, atomically applies, persists last-known-good, and reports active version. Detailed rules are in `CONFIGURATION_AUTHORITY.md`. |
| **Local maintenance / bench** | Physical/USB access (Uno USB 9600, ESP32 USB 115200/portal) is a technical maintenance and diagnostic pathway. It must be audited where the platform supports it and must never grant farm operational authority. It does not bypass Uno safety validation. |

## 4. Transport boundaries

| Path | Parameters | Authority and permitted use | Not permitted / not promised |
| --- | --- | --- | --- |
| **Uno local control** | Direct sensor/relay/servo wiring | Sole real-time control and safety loop | Cloud dependency, unverified pin assumptions |
| **ESP32–Uno UART** | 9600 8N1. Existing candidate-baseline newline ASCII (`RTC`/`RTCERR`, `EGG`, `CFG` with seq + CRC-16/CCITT-FALSE, `ACK,CFG`/`ERR,CFG`, `{"t1","h1"}`, `EVT,COMPLETE`) is source-only baseline behavior, not v1. `PROTOCOL_V1.md` defines the proposed v1 framed `uart-frame-v1` binding (`@SH<ver><type>,<seq>,<len>,<payload>,<crc>`) carrying v1 semantics compactly; v1 receivers reject legacy lines explicitly. | Current baseline semantics must be migrated into the v1 framed contract and verified; no actuator/brooder commands or pins may be invented outside the approved contract; legacy raw UART lines must not be mixed with or silently parsed as v1; raw cloud JSON must never be passed through to the Uno. |
| **Uno USB serial** | 9600 8N1 | Development, bench diagnostics, and (only as specified by the v1 local operator contract and owner authorization) local operator command channel | Primary production Flutter interface; Android direct serial control |
| **ESP32 USB serial** | 115200 8N1 | Provisioning, diagnostics, reset/portal commands; no key/password logging | Assumed mobile control channel; general operator command channel |
| **Flutter cloud path** | HTTPS via Supabase | Production farmer-facing monitoring and owner settings/lifecycle requests; desktop Hardware Console diagnostics (clearly labelled, simulator distinct) | Direct actuator command dispatch in v1; hidden-button-only authorization; Android USB serial promise |
| **Cloud command queue** | None in v1 | Not authorized. Draft `supabase/drafts/v2-start-stop/` is preserved as reference only; `bridge-sync` rejects control operations | No command table/route/dispatcher in this increment |
| **Local operator command channel** | Desktop/diagnostic serial, subject to v1 command envelope, device identity, owner authorization, command ID/idempotency/expiry, and local validation | Explicit operator action, e.g. brooder start/stop, permitted actuator request; audited | Cloud relay or unauthenticated serial control; treating ACK as physical verification |

Unsupported protocol versions and malformed legacy text/JSON frames must be rejected explicitly, not silently reinterpreted. The existing Flutter legacy serial JSON dialect matches no current firmware and remains diagnostic/historical, not the v1 contract.

## 5. Brooder lifecycle authority

- The owner reports that a brooder chamber and dedicated brooder fan physically exist (2026-12-29). Identity, pin/relay mapping, polarity, ratings, airflow direction, sensor location, and power budget remain unverified; no pins or fan control are defined here.
- **Explicit activation only.** Brooder operation begins only through an explicit authorized operator activation. It must never auto-start from incubation day, hatch date, batch completion, reset, boot, or a restored EEPROM default.
- **Independent lifecycle states.** Incubator and brooder have separate lifecycle and readiness states. Incubator completion, cloud `Completed`, or app Finish Batch must not start, stop, or alter the brooder, and vice versa unless an approved interlock explicitly requires it.
- **Simultaneous operation** is allowed only where separate hardware, power capacity, and approved safety/interlock policy permit it. The listed 12 V 2 A (24 W) supply versus 25 W bulb load conflict is unresolved and must be resolved by physical/electrical verification before assuming simultaneous or brooder loads are supported.
- **Brooder fan** is an intended product capability per the owner decision, but firmware/app control must wait until the physical fan is mapped, rated, and confirmed. Status must distinguish confirmed present, confirmed absent, and unknown; do not create a toggle merely because the design has room.
- Brooder lifecycle remains local-first. Cloud persistence of brooder lifecycle events is an additive future increment after event semantics are approved. Brooder UI layout, placement, and interaction design are delegated to Kath and are not prescribed by this contract.
- The physical brooder safety thresholds (temperature/humidity control bands, fault behavior, cutoff) are **TBD** and require evidence and safety approval; they are not invented here.

## 6. Failure and authority matrix

Thresholds, stability intervals, and recovery durations are **TBD** per `SAFETY_REQUIREMENTS.md`; the behaviors below are authority/safe-direction statements, not numeric limits.

| Condition / event | Who decides | Local behavior (required direction) | ESP32 / cloud / UI behavior |
| --- | --- | --- | --- |
| Valid sensors, valid active config, valid time | Uno | Runs local control, turning schedule, and safety checks from active configuration | ESP32 forwards telemetry; Supabase stores; UI shows reported/cloud values with timestamps |
| Sensor missing / invalid / stale / implausible | Uno (local fault policy) | Never forces heater ON; enters defined sensor-fault safe state, raises explicit fault, blocks automatic heating recovery until defined recovery + reset/ack where required | Reports fault/unavailable status; no fabricated readings; UI shows explicit fault/stale/unknown, not OFF |
| Over-temperature detected by primary sensor | Uno (local safety policy) | Drives defined safe state and latches/raises fault per safety requirements; recovery only under defined conditions | Telemetry reports fault; UI alarms; cloud cannot override |
| Independent over-temperature cutoff trips | Physical safety hardware | Removes heater power independent of firmware; controller observes/recovers per approved procedure | Telemetry may report loss/fault; never treated as software-controlled |
| Clock missing / unsynced / `RTCERR` | ESP32 provides status; Uno decides time-dependent behavior | No fabricated time; no scheduled turning on missing/invalid time; day/turning state marked unknown/held per safety rules; heating control is not made dependent on cloud time | ESP32 reports `clock_status`; uploads without trusted clock carry no fabricated `measured_at`; UI shows clock uncertainty |
| ESP32–Uno UART link lost / `lines=0` | Uno remains independent | Local control and safety continue on active config; no loss of local interlocks | ESP32/UI show link loss/stale/unavailable; bench bridge must not make a dead UART look online |
| Wi-Fi / internet / cloud loss | Uno remains independent | Local control, turning, safety, and local lifecycle continue; config stays last-known-good | ESP32 queues/backs off within limits; UI shows stale/offline honestly; no cloud dependency for start/stop safety |
| Supabase outage / poll failures | Uno remains independent | Continues with locally validated active config; no silent default switch | ESP32 retains last-good NVS copy and version; retries classified; UI distinguishes desired vs active/stale |
| Configuration invalid, incomplete, or unreachable | Uno validation authority | Rejects whole config, keeps last-known-good or enters defined not-ready/fault; never silently accepts partial defaults or out-of-limit values | ESP32 keeps last-good cache; reports result/readback; UI shows desired vs active/rejected separately |
| ESP32 reset / brownout / re-provision | Uno remains independent | Control unaffected; UART/time/config resume only after validation | ESP32 restarts provisioning/network; pending RAM queue lost; no key/password logging |
| Uno reset / power loss / restoration | Uno boot policy | Outputs inactive before output mode; safe initialized state; no auto-start of incubation/brooder from boot/reset; restore validated LKG or defined fault | ESP32 reports unavailable until fresh valid status; UI shows unknown/not-ready, never inferred ON/OFF |
| Actuator ACK / timeout / no feedback | Uno reports application; sender interprets | ACK confirms receipt/application of logical state only; timeout is `outcome_unknown`, never proof of rejection or physical state | UI distinguishes commanded-unverified / reported-by-controller / physically-verified (not available now); no "physically verified" claim |
| Brooder not explicitly started | Uno local lifecycle | Brooder outputs remain inactive; no auto-start from day/hatch/completion/reset/boot | UI/backend shows stopped/unknown honestly; cloud lifecycle does not actuate hardware |
| Brooder fan unmapped / unverified | Engineering/physical gate | Fan control unavailable; status unknown/unverified, not a toggle | UI must not expose working fan control until verification |

## 7. Local maintenance and bench access

- Local maintenance covers physical access, Uno USB 9600 diagnostics/bench commands, ESP32 USB 115200 provisioning/diagnostics, and the ESP32 setup portal. It exists for engineering, provisioning, recovery, and bench diagnostics.
- It is separate from the farm authorization model: it never grants a user farm-owner authority over batches/settings/lifecycle in Supabase, and it does not authorize hosted writes or production access.
- Maintenance actions that can affect a device must be attributable and audited where the platform supports it (device/bench log, portal/serial log, or cloud audit for cloud-side actions), and must not log secrets (device keys, Wi-Fi passwords, anon/service keys).
- Bench builds/flags must not be deployed to operational hardware; physical safety verification and Mary Charlyn Aguirre's sign-off gate heater-connected operation.

## 8. Open items and dependencies

1. `SAFETY_REQUIREMENTS.md` and `HARDWARE_MAP.md` must supply verified relay polarity/inactive levels, boot-safe sequence, sensor fault/recovery behavior, over-temperature response, independent cutoff, pin map, and power budget; until then thresholds/pins here remain **TBD**.
2. Confirm and document the canonical Uno baseline cleanup (remove bench force-ON flags from `arduino-smarthatch`) and ESP32 v2 bridge review before implementation.
3. Define the v1 local operator command channel and framed UART extension in `PROTOCOL_V1.md`; no cloud command queue in this increment.
4. Confirm brooder hardware mapping, fan relay/driver, chamber sensor, and brooder settings/thresholds through physical verification; Kath owns brooder UI layout.
5. Separately verify hosted TEST state when authorized; production MAIN remains untouched.
