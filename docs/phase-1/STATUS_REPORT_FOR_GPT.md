# SmartHatch Phase 1 Status Report and Clarification Request for GPT

- **Date:** 2026-12-29
- **Prepared for:** GPT, continuing the "Review Brooder Actuations" discussion
- **Dedicated repository:** https://github.com/J-Akiru5/SmartHatch
- **Base commit for this report:** `46351aaad89eaccd13917c247b272334b0d1c817` (`main`)
- **Companion checklist:** https://github.com/J-Akiru5/SmartHatch/blob/main/docs/phase-1/PHYSICAL_AND_HARDWARE_CHECKLIST.md
- **Scope:** Phase 1 read-only status report. No application code, firmware, database, or hardware was changed in this step. This push adds the physical/hardware checklist and this report only.

**Evidence basis:** Clean consolidated snapshot `S:\Dev\SmartHatch-wt-consolidated` (`main-snapshot` @ `46351aa`) was treated as the source of truth for the public repo. The primary `development` checkout `S:\Dev\SmartHatch` (@ `b779397`) is dirty and older in parts; it was read only for drift comparison. Four independent read-only reviews covered firmware, protocol, safety/QA, and architecture; follow-up read-only reviews covered physical/hardware checklist drafting and backend/frontend status. No tests, builds, hardware operations, database calls, or deployments were run in Phase 1.

**Secrets:** No credentials, device keys, anon/service keys, `.env` contents, WiFi passwords, or private tokens are included in this report.

## 1. Executive status

| Area | Current status | Ready for Phase 2/3? |
| --- | --- | --- |
| Frontend (Flutter) | Working cloud monitoring, setup/finish flows, disabled physical Start, local Hardware Console simulator, legacy serial protocol parser | Not yet: serial protocol matches no current firmware, required commands absent, unknown states shown as OFF, brooder hidden |
| Backend (Supabase) | 14 migrations; `sensor-ingest` v2 and `device-settings` read function in snapshot; v2 ingest/settings SQL and tests present | Not yet: hosted deployment unverified/contradictory, no command queue, `latest_reading` missing from migrations, brooder absent |
| Firmware | Multiple incompatible Uno variants; ESP32 v2 bridge exists in snapshot; legacy ESP32 sketch remains | No: no safe canonical image; final-called v20 forces bulb ON on DHT failure; advanced branch keeps bench overrides |
| Integration / bench | README reports v20 Uno final flashed, ESP32 v2 flashed/provisioned, bench bridge forwards Uno USB readings to TEST | Unverified: v2 README says source-only, ESP32-Uno UART reports `lines=0` |
| Automated tests | Flutter tests exist; ESP32 v2 native protocol tests exist (21 cases); backend mock/local SQL harness exists | Not verified: Phase 1 ran none; no Uno firmware tests or HIL; key serial/command gaps untested |
| Physical verification | Checklist drafted and published with this report | Not started: checklist status is NOT STARTED |

**Bottom line:** The project is not ready for Phase 2/3 implementation or powered/egg operation. The immediate blockers are safety behavior, canonical firmware identity, definable command/protocol semantics, and unresolved physical facts. Phase 2 contract design should wait for the answers below and owner decisions.

## 2. What is on the dedicated repository

The public `J-Akiru5/SmartHatch` `main` snapshot at `46351aa` contains:

- Flutter app source under `lib/`, platform folders, and Flutter/backend tests under `test/`.
- Supabase migrations under `supabase/migrations/` (14 files), Edge Functions `sensor-ingest`, `device-settings`, `bridge-sync`, and shared helpers.
- Firmware source including `arduino-v20-stable`, `arduino-smarthatch`, `esp32-smarthatch-v2`, `esp32-smarthatch`, and legacy `arduino/SmartHatch_Uno` and `SmartHatch_Combined`.
- Consolidated README, docs, hardware reviews, handoff evidence, and `tools/bench/forward-uno-to-test.ps1`.

**Repository checks performed:**

- The snapshot worktree was clean before this docs push.
- `lib/` and `supabase/` in `main-snapshot` have no diff against the consolidated branch `feat/smarthatch-consolidated-20261228`; both frontend and backend software are already present on the dedicated repo.
- Primary `development` @ `b779397` is behind the snapshot for backend work (it lacks the D44 migrations and `device-settings`, for example) and has dirty firmware edits. It was not overwritten.
- This push adds only:
  - `docs/phase-1/PHYSICAL_AND_HARDWARE_CHECKLIST.md`
  - `docs/phase-1/STATUS_REPORT_FOR_GPT.md`

**Coordination note:** Your closing guidance is recorded as a standing constraint for future implementation: preserve original Git history, avoid rewriting the existing architecture wholesale, keep changes on dedicated branches, and deliver one coherent, reviewable, tested system rather than disconnected rewrites.

## 3. Frontend (Flutter) status

### Verified current behavior

- **Startup/auth:** Requires build-time Supabase URL/anon key; accepts only the allowed MAIN target unless built for TEST with an explicit flag. Normal launch goes through Landing and AuthGate; private content requires a verified, non-anonymous email/password account. Anonymous sign-in is no longer used.
- **Cloud monitoring:** Home reads shared workspace data with legacy account-scoped fallback; Active Incubation reads `latest_reading(sessionId)` with a 60 s refresh while visible; the Home status pill refreshes on a 30 s loop. Values are server-classified; local serial readings are not mixed into cloud readings.
- **Setup / Start:** `Start Incubation` is disabled unconditionally (`lib/screens/incubation/incubation_checklist_screen.dart`); copy states this version cannot send a Start command and completing the current batch will not enable Start. No UI path calls `createSession` or the 8-parameter `start_incubation`.
- **Finish Batch:** Owner-only guarded flow with validation and readback through `shared_submit_result`; the dialog explicitly says it closes the record and does not switch off the incubator. Overdue batches are not auto-completed.
- **Hardware Console:** Desktop-only (`dart:io`/`flutter_libserialport`) 9600 8N1 serial diagnostics, plus a clearly labelled local simulator. Relay chips for incubator bulb, humidifier, circulation fan, and exhaust call `setActuator`; egg-turner chip is display-only. The Start Batch dialog only changes the simulator preview and states no physical Start.
- **Honest labeling already present:** Simulator is labelled; receipt-only serial readings are suppressed in the readings/LCD panels rather than shown as live; cloud cards show server status/timestamps/freshness without client-side recalculation; Batch Details refuses unverified readings.
- **Brooder absent from UI:** A test explicitly asserts no visible "brood" label on every screen/widget (`test/incubator_only_ui_test.dart`). Internal `IncubatorController` still contains brooder logic (`startBrooding`/`stopBrooding`, schedules, local 45-60% humidity, 10/40 degC cutoff) but no screen calls it.

### Critical frontend/protocol gaps

- **Dialects do not match:** Flutter expects newline JSON with `type: command|ack|telemetry`, string command ID, boolean `success`, `incubator.temperature`/`humidity`, `actuators` map, `turning` block. Final-called v20 prints plain text `Temperature:`/`Humidity:` on USB serial; advanced Uno uses `t1`/`h1`/`CFG`/`ACK` only on ESP32 UART; legacy Combined uses numeric IDs and `status`/`message`, not Flutter fields. Any current firmware fails to produce a Flutter-compatible command ACK.
- **Unknown is shown as OFF:** `ArduinoTelemetry.fromJson` fills absent actuators with `false` and missing `turning.active` with `false`; controller `actuatorOn` defaults false. Tests codify this (`test/arduino_protocol_test.dart`). A connected board can therefore show OFF for unobserved actuators.
- **ACK overclaim:** `hardwareVerified` is permanently `false`, yet `setActuator` updates local state to `confirmed` on success, and timeout/rejection render `ERR`; there is no "outcome unknown" state and no physical feedback.
- **Readiness overclaim:** `ready` means only port open + at least one parsed telemetry frame within 6 s; any `{"type":"telemetry"}` payload (even empty) qualifies. Readiness is not consumed by screens; commands are allowed when connected, not necessarily ready.
- **Other misleading states:** HardwareStatusPill maps server freshness to one-word `Online`/`Offline`; a fresh row can come from the bench bridge while UART is down. Legacy live status card hardcodes "No updates... Bluetooth" and "Egg turning: No update" even though transport is USB serial. Turning chart/status is not backed by physical feedback.
- **No support for required commands:** No command model/encoder/parser exists for `SET_ACTUATOR` beyond generic actuator JSON, and none for `START_BROODER`, `STOP_BROODER`, `SET_BROODER_CONFIGURATION`, `SET_INCUBATOR_CONFIGURATION`, or `REQUEST_STATUS`. Incubation settings UI saves cloud targets only; it sends no controller command. Firmware CFG (`ESP32 -> Uno`) is not emitted/read by Flutter and v20 ignores it.

### Frontend tests

Existing tests cover protocol parser shapes, readiness state machine, local simulator/brooder schedule, cloud reading freshness/fallback, Finish Batch validation, Start-disabled behavior, and honest labeling. Gaps: no tests for `LibSerialPortArduinoService` framing/timeouts/pending ACK correlation, no `setActuator` behavior tests, no connected Hardware Console tests, no real firmware fixtures, no command/config/status tests, and tests currently lock in absent-actuator-false and any-telemetry-ready behavior. No tests were run in Phase 1.

## 4. Backend (Supabase) status

### Components present in source (snapshot)

- **Schema/migrations (14):** legacy base tables (`active_settings`, `incubator_presets`, `incubator_sessions`, `sensor_readings`); SHARE access/ownership/result/notification/audit tables and RPCs; completion authorization hardening; SEC-06 batch-scoped tables (`trusted_devices`, `device_batch_links`, `incubation_sensor_readings`, `ingest_nonces`); atomic `ingest_sensor_reading_v2`; D44 admin/catalog/per-batch settings tables and RPCs; 8-parameter `start_incubation`; preset/admin seed.
- **Edge Functions:** `sensor-ingest` (requires `X-Device-Id`, `X-Device-Key`, nonce, timestamp, `schema_version: 2`; calls service-role `ingest_sensor_reading_v2`); `device-settings` (accepts `X-Device-Key` or `X-Device-Token` alias, rejects conflicting pair; request `schema_version: 1` optional; calls `read_device_settings_v2` and returns `api_version: 2`); `bridge-sync` (local candidate only, `api_version: 1`, event/reading/reconciliation only, default fail-closed, refuses MAIN). No command Edge Function exists.
- **Settings path:** `device-settings` read-only poll; writes happen through authenticated RPCs `shared_save_batch_settings` and `admin_upsert_incubator_preset` (owner/operations/admin, mandatory reason, audit). Device settings resolve per-batch override first, then species preset; ESP32 v2 polls and sends `CFG` to Uno. v20 ignores `CFG`.
- **Telemetry path:** ESP32 v2 and the bench fallback post v2 bodies to `sensor-ingest`; RPC verifies device key hash, active enabled link, Active batch, nonce replay, and inserts or returns idempotent existing sample. Nonce cleanup/expiry is not implemented.
- **Auth record:** D43 originally specified `X-Device-Token` and numeric `schema_version: 1`; D44 amendment (2026-12-10) makes `X-Device-Key` canonical and `X-Device-Token` an alias in `device-settings`. `sensor-ingest` still requires schema 2; `device-settings` request schema 1 / response `api_version` 2; `bridge-sync` remains api 1. No HMAC is used.
- **Brooder/backend:** no brooder table, settings, commands, or lifecycle anywhere in backend. K06 excludes brooder from farmer-app scope; the current brief asks for brooder standardization, so scope must be resolved.

### Backend gaps and contradictions

- **Hosted state unverified:** Snapshot README says TEST migrations are applied and both v2 Edge Functions deployed. D44/migration headers say the D44 files are local-only, not applied/deployed. Hardware reviews contain conflicting claims about MAIN/TEST and Start/Stop foundation applied vs NOT APPLIED. Source cannot establish hosted truth.
- **`latest_reading` absent from source:** App and README refer to `latest_reading(13)` / `latest_reading(sessionId)`, but no migration or function definition in the repo defines it. Fallback direct table read loses server freshness fields; the 2-minute freshness rule is not implemented in repo.
- **Migration chain not self-contained:** D44 per-batch settings migration expects `active_settings.session_id`, `active_settings_select_batch`, and `active_settings_session_uidx` that no migration creates (tests/preflight assume TEST already has them). 8-parameter `start_incubation` assumes an existing 6-parameter function also not defined in the migration chain. A fresh deploy from migrations would not reproduce TEST.
- **No cloud command queue:** No command tables/Edge route/routines for the six commands exist in migrations. Draft `supabase/drafts/v2-start-stop/` contains `device_commands`/`batch_stop_state`/`batch_events`, but README says NOT APPLIED; it has no dispatcher, no Start-result routine, and no device polling route. `bridge-sync` explicitly rejects control operations. `device-settings` is read-only.
- **Legacy tables:** Legacy ESP32 sketch targets `public.sensor_readings`, `incubator_settings`, `incubator_events`; only `sensor_readings` exists in migrations (and client writes are revoked). Other two tables are absent from source.
- **Snapshot vs primary drift:** Primary `development` lacks D44 migrations, `device-settings`, and v2 SQL harness; snapshot has them. Primary dirty tree is not the published truth.

### Backend tests

Existing tests include Edge request-validation tests for `sensor-ingest` (9 cases) and `device-settings`; disposable local PostgreSQL harness with SQL assertions for settings/admin/device auth/Start; SHARE SQL tests; Node bridge/monitoring mock suites; and mock-only integration tests. Gaps: no test calls `ingest_sensor_reading_v2`; no test covers `latest_reading`; local harness injects the missing schema prerequisites, masking migration-chain gaps; hosted JWT/RLS/Postgres/transaction behavior is untested; no command/queue/brooder tests. No tests were run in Phase 1.

## 5. Firmware, safety, and integration status

### Firmware variants and critical conflicts

- **`arduino-v20-stable` (snapshot README names final flashed Uno):** Uno, DHT22 D2; bulb D10 37.0/39.0 degC; D6 humidifier fixed 20 min ON / 5 min OFF, ON at boot; D12 fan pulse; D5 disabled; D7 buzzer; D3 servo parked; ESP32 UART A0/A3; LCD fixed `CHICKEN D1/21`; no turning schedule, profile, or CFG parser; USB serial is human-readable text. **DHT failure forces D10 bulb ON while header/banner say bulb OFF.** Relay pins set OUTPUT before inactive level (boot glitch risk).
- **`arduino-smarthatch` (snapshot advanced):** Adds profiles, humidity feedback, fan control, CFG parsing with sequence and CRC-16/CCITT-FALSE and ACK/ERR, two-slot EEPROM journal, start-date-anchored 4 h turning schedule, servo move cap, relay write-before-OUTPUT boot fix, Quail 18/15. Still keeps `FAULT_KEEP_BULB_HUMIDIFIER_ON=true` and `FORCE_HUMIDIFIER_FAN_ON=true` and energizes outputs at boot when override enabled; D5 enabled in snapshot (`HUMIDIFIER1_ENABLED=true`). No USB host command handler (ESP32 UART only). Primary dirty working tree is different: D5 disabled, hardcoded Chicken Day 1 = 2026-12-09 with fake RTC sync, immediate-output override.
- **`SmartHatch_Uno.ino` (legacy committed):** DHT11, plain-text protocol, full simple brooder lifecycle (`BROODER_START`/`BROODER_DAY`/`BROODER_STOP`) with D4 DHT11/D11 bulb/D8 buzzer; D5 brooder humidifier always off; no firmware 10/40 degC brooder cutoff; allows brooder start during active incubation and resets brooder day on retry; 2 h turning; no over-temp cutoff.
- **`SmartHatch_Combined.ino` (legacy committed):** DHT11, JSON numeric ID/cmd/status dialect; brooder control runs unconditionally from boot with fixed 30-32 degC / 45-60% RH; no lifecycle/start/stop; 39 degC software cutoff only turns bulb off; climate continues after batch complete; stale sensor values retained while `valid:false`; invalid EEPROM auto-starts Chicken; no over-temp latch/alarm.
- **`esp32-smarthatch-v2` (snapshot only):** FreeRTOS split networking/UART; portal + USB serial provisioning into NVS; verified TLS; SNTP + DS1307; queue/backoff/idempotent sample IDs; `device-settings` poll with `settings_version`; UART `RTC/EGG/CFG` + `ACK,CFG`/`ERR,CFG`; `{"t1","h1"}` ingest; `EVT,COMPLETE` intentionally not ACKed. No actuator/brooder control and no cloud command channel. Native protocol tests (21 cases) reported passing in README; not rerun in Phase 1.
- **`esp32-smarthatch.ino` (legacy):** DS1307/UART bridge posting legacy `sensor_readings` with placeholder creds and `setInsecure()`, one RAM retry slot, no device identity/batch/clock fields.

### Safety summary

- No variant has an independent hardware over-temperature cutoff, watchdog, or physical actuator position/current feedback; thermostatic safety currently relies on the same DHT that can fail.
- v20 and advanced override builds can heat during sensor failure; v20 boots with humidifier ON; boot-order/polarity risks remain; no safe stop path from Flutter; Finish Batch does not switch off hardware.
- Relay active-LOW, buzzer active-HIGH, DHT11 vs DHT22, D5/D8/D9/D11 roles, D10/D11 loads, D12 vs D9 fan identity, LCD address/size, servo angles (45/90/135 vs 0/90/180), RTC presence, and ESP32-UART wiring are unverified physical conflicts.
- Power budget conflict: listed 12 V 2 A (24 W) supply vs listed 25 W bulbs plus other loads; separate 5 V relay/servo supply and common ground need verification.
- Brooder fan: no `brooderFan` in Flutter or firmware; no physical fan confirmed anywhere. If installed, mapping must be confirmed before software assumes it.
- Bench status per snapshot README: Uno v20 on COM8 prints real Temperature/Humidity; ESP32 v2 reportedly flashed/provisioned; ESP32-Uno UART reports `lines=0`; bench bridge forwards COM8 readings to TEST every 30 s. These are README claims, not Phase 1-verified facts. The v2 README itself says source-only/not flashed.

## 6. Status against your prior brooder acceptance criteria

The final acceptance list from the "Review Brooder Actuations" conversation is preserved below with its current Phase 1 status.

| Acceptance criterion from GPT | Current status (2026-12-29) |
| --- | --- |
| Incubator works independently | NOT VERIFIED. No physical test; current called-final v20 has heater-ON sensor fault. |
| Brooder works independently | NOT VERIFIED / NOT ESTABLISHED. Legacy Uno has simple lifecycle; Combined always runs; newer firmware has none; physical brooder existence unconfirmed. |
| Both can operate simultaneously when appropriate | NOT VERIFIED. Legacy sketches can run both; power budget and interlock policy unresolved. |
| Brooder requires explicit operator activation | NOT MET across the stack. Combined starts automatically; legacy Uno explicit; v20/advanced no brooder; Flutter hidden. |
| Brooder fan has a confirmed physical mapping, if installed | NOT VERIFIED. No `brooderFan` in code; no confirmed physical fan. Checklist requires physical confirmation. |
| Frontend commands match firmware commands | NOT MET. Four incompatible dialects and no command handlers for the required six commands. |
| ACKs are not confused with physical verification | NOT MET / PARTIAL. `hardwareVerified=false` exists, but UI/controller mark ACK success as confirmed, timeout as failed/ERR, and unknown actuators as OFF. |
| Sensor failures produce defined safe behavior | NOT MET. v20 and advanced override force heater (and some outputs) ON on DHT failure; no independent cutoff. |
| All software integration tests pass | NOT VERIFIED. Phase 1 ran no tests; current tests miss serial commands, firmware behavior, and integration. |
| Physical tests are separately documented and passed | NOT STARTED. Physical/hardware checklist published with this report; nothing executed. |

## 7. Clarifications requested from GPT

Please answer by number. If any item is actually an owner decision rather than yours, flag it for Master Jeff.

1. **Safety priority and phase gate:** Given the called-final v20 image forces the heater ON on DHT failure, and the advanced branch still has bench overrides forcing outputs ON, do you agree that producing a safe canonical firmware image is the first gate before any protocol/UI implementation? What conditions must be met before Phase 2/3 proceeds?
2. **Canonical firmware baseline:** Should we base the next Uno iteration on snapshot `arduino-smarthatch` (CFG, turning, EEPROM journal, boot-order fix) after making the fault behavior safe, or strip/maintain `arduino-v20-stable` (what README says is flashed) and bring features forward? Should legacy `SmartHatch_Uno`/`SmartHatch_Combined` remain frozen as historical references?
3. **Bench override policy:** How should we treat the earlier "Old bench override" choice for DHT failure (keep bulb/humidifier/fan ON)? Do you recommend prohibiting it in any image that can be connected to a heater/eggs, allowing it only behind an explicit compile-time bench mode with physical heater disconnect, or something else? What sensor-failure safe state and recovery/latch rule should Phase 2 propose?
4. **Command authority and transport:** We lean toward local-only authority on the Uno, with explicit local operator commands and cloud/telemetry/settings read-only (consistent with D41). Should the six commands be local-only, cloud-dispatched, or both? Should Flutter talk to Uno USB at 9600, ESP32 USB at 115200, or remain cloud-only with serial reserved for diagnostics? What is the Android story if direct serial is required?
5. **Protocol contract:** What exact versioned command/response and telemetry contract do you want? Please flag required fields for: protocol/firmware version, device/batch identity, command ID/sequence, idempotency, ACK stages, error codes, tri-state actuator/readiness state, sensor validity/freshness, and `REQUEST_STATUS`. Should old text/JSON frames be rejected explicitly rather than silently parsed?
6. **ACK semantics and UI wording:** Do you agree that an ACK confirms only receipt/application by firmware, never physical actuator state, and that UI should distinguish "commanded (unverified)", "reported by firmware", and any future physically verified state? Should timeout show "outcome unknown" instead of failed/ERR?
7. **Unknown-state model:** Should actuators, turning, and brooder state become explicit tri-state/nullable values (`on`, `off`, `unknown`) in protocol, controller, and UI, replacing all missing-to-false defaults and the current "any telemetry frame = ready" rule? What should readiness require?
8. **Brooder scope and lifecycle:** The current brief requires brooder standardization, while earlier K06 material excluded brooder from the farmer app. Which governs? For Phase 2, should we define explicit `START_BROODER`/`STOP_BROODER` with operator confirmation, no automatic start from day/hatch/completion/boot, independent incubation/brooder operation where hardware allows, and optional `brooderFan` only when physically mapped and confirmed? Does brooder need backend persistence now or can it remain local-only initially?
9. **Configuration source of truth:** Are Supabase `active_settings`/preset targets the source of truth, or should controller CFG/EEPROM be authoritative? Should `SET_INCUBATOR_CONFIGURATION`/`SET_BROODER_CONFIGURATION` be immediate commands with readback, or cloud settings polls? How should we reconcile D43 token/schema 1 vs D44 canonical `X-Device-Key` (with alias) and the current version matrix (`sensor-ingest` schema 2, `device-settings` request 1/response api 2, `bridge-sync` api 1)?
10. **Backend source gaps:** Are you aware of an external definition for `latest_reading` and the missing migration prerequisites (`active_settings.session_id`, unique index/policy, 6-parameter `start_incubation`), or should we add additive migrations to make the chain self-contained? Which conflicting deployment record should we trust? We will keep TEST-only; production MAIN remains untouched. Should the draft `v2-start-stop` tables be ignored for now?
11. **Testing and verification bar:** What minimum software tests and physical tests must be written and passed before Phase 3/5 acceptance? Are host-side tests plus protocol fixtures plus compiled firmware sufficient for software verification, with physical tests separately documented and passed on the checklist? Do you require a specific split between "software integration tests pass" and "physical tests documented/passed"?
12. **Continuity and missing context:** Is there any decision, preference, or constraint from the earlier "Review Brooder Actuations" conversation beyond the ten acceptance criteria and the preserve-history/dedicated-branch guidance that we should treat as binding? If you recommend a first reviewable increment, what should it contain so the six-agent work stays coherent rather than producing disconnected changes?

## 8. Requested response format

Please reply with:

- Answers numbered 1-12.
- Any corrections to our status summary.
- A recommended Phase 2 order and the first reviewable branch/increment.
- Any clarification questions you need from Master Jeff.

No implementation will start until Phase 2 contracts are agreed and the safety/architectural decisions are resolved.
