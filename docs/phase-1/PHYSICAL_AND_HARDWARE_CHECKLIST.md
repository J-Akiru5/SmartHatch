# SmartHatch Physical Checks and Hardware Verification Checklist

- **Date:** 2026-12-29
- **Purpose:** Phase 1 follow-up verification before Phase 2 contract design and Phase 3 implementation
- **Applies to:** Incubator and brooder hardware, Uno controller, ESP32 bridge, sensors, relays, power, and enclosure
- **Overall status:** NOT STARTED
- **Google Docs use:** Standard Markdown with headings, bullets, simple tables, and Unicode checkboxes. Import into Google Docs via File > Open > Upload (or paste as Markdown); checkboxes can be converted to Google Docs checklist items if desired.
- **Evidence rule:** A check is PASS only when the expected result is directly observed and recorded with instrument, actual value, and notes. Source review, assumptions, or relay logic alone are not physical evidence. Never fabricate a result. Never print or capture secrets (WiFi passwords, device keys, anon/service keys, `.env` contents).

- **Safety rule:** The physical safety approval authority is Mary Charlyn Aguirre (owner-designated); her sign-off is pending and is required before heater-connected physical operation. Use disconnected or approved dummy/current-limited loads. This checklist does not authorize eggs, live heater operation, flashing, production access, or database changes. Stop immediately on smoke, odor, discoloration, abnormal heat, relay chatter, unexpected actuator movement, reset/brownout, exposed conductor, or water leak.

**Owner-reported context (2026-12-29):** Master Jeff reports that the brooder chamber, dedicated brooder fan, and all listed hardware exist. This is owner-reported context only; it does not replace physical inspection or measurement. Confirm identity, mapping, ratings, polarity, wiring, and behavior directly in the checklist.

## Part A - Physical Checks

**Scope:** Physical verification of SmartHatch incubator and brooder electronics using disconnected or approved dummy/current-limited loads.

**Check order:** Execute sections 1 to 9 in order. Do not skip ahead or connect a load because an earlier check passed; unresolved stop conditions block all downstream powered tests.

**Result values:** PASS = expected result directly observed and recorded. FAIL = unsafe or incorrect behavior. NOT VERIFIED = untested or insufficient evidence. NOT INSTALLED = hardware/function confirmed physically absent. N/A = not applicable only when hardware/function is confirmed absent/not in scope and approved. Never treat "not installed" as "not verified" or vice versa.

### 1. Pre-Work Safety Gate and Stop Conditions (A1-A9)

- ☐ **A1 Record the evidence header.** Complete date, tester, board IDs, Uno/ESP32 firmware hashes, source commit, instrument IDs, and test location. **Pass:** header is complete and legible before any power is applied.
- ☐ **A2 Confirm no eggs and no animals.** Inspect incubator, brooder, trays, and surrounding area. **Pass:** no eggs, chicks, or animals present; test area is clear and supervised.
- ☐ **A3 Prohibit real heater operation.** Keep bulb/heater physically disconnected for all Part A checks; use only approved dummy/current-limited loads. **Pass:** heater leads are isolated and labelled; no real heater is connected and no unsupervised powered heater testing is planned. Any real-load test requires a separate written procedure and qualified electrical/safety approval.
- ☐ **A4 Obtain qualified electrical/safety review.** **Qualified electrical/safety person required.** Before energizing, have them inspect mains/PSU wiring, protective earth, fusing, isolation between logic and mains, relay contact ratings, and over-temperature protection. **Manufacturer data required** for PSU, relay module, loads, servo, and cutoff. **Pass:** signed pre-energization approval and data available; if unavailable, stop.
- ☐ **A5 Resolve the power budget.** **Qualified electrical/safety person required.** Record actual PSU nameplate, bulb nameplate, humidifier, fan, servo, relay-coil, and logic loads. Known unresolved conflict: 12 V, 2 A supply is 24 W while listed bulbs are 25 W. **Pass:** measured/nameplate budget and peak-current plan approved; any unknown limit: record actual value / engineering approval required. If not approved, stop before connecting loads.
- ☐ **A6 Verify independent over-temperature cutoff.** **Qualified electrical/safety person required; manufacturer data required.** Confirm a hardware cutoff independent of Uno/ESP32 firmware, rated for the heater circuit, with documented trip/reset behavior. **Pass:** installed, inspected, and approved with trip limits recorded. Absence means STOP - no real heater operation.
- ☐ **A7 Confirm firmware identity.** Record flashed Uno and ESP32 identity without flashing or erasing: board labels, USB status, approved readback/hash, and source path. The top-level README names `arduino-v20-stable` as final Uno and `esp32-smarthatch-v2` as ESP32; the v2 README says source-only/not flashed. **Pass:** identity and hash recorded for both boards; mismatch or unknown = NOT VERIFIED, not assumed.
- ☐ **A8 Freeze unresolved hardware conflicts.** Resolve or explicitly block: DHT11 vs DHT22, relay/buzzer polarity, D5/D8/D9/D11 loads, 12 V 2 A vs 25 W bulb, servo park vs turning, ESP32 UART lines=0, and absence of watchdog/over-temperature cutoff. **Pass:** each conflict has an owner, observed state, and disposition; unresolved conflict blocks the affected test.
- ☐ **A9 Apply stop conditions immediately.** Stop and de-energize on smoke, odor, discoloration, abnormal heat, buzzing/chattering relays, unexpected fan/heater/humidifier/servo movement, Uno/ESP32 reset/brownout, exposed conductor, water leak, or any result differing from the safe expected state. **Pass:** stop condition recorded and test not resumed until qualified review. Never fabricate a result.

### 2. Unpowered Inspection (B1-B9)

- ☐ **B1 Verify isolation and photograph as-found state.** Unplug PSU, USB, and all load supplies; confirm zero voltage with a meter before touching wiring. **Pass:** de-energized, photos and board IDs recorded before any wire is moved.
- ☐ **B2 Inspect power and mains safety.** **Qualified electrical/safety person required.** Check earth/PE, fuse, mains terminals, insulation, strain relief, creepage/clearance, and separation of mains, 12 V, and logic wiring. **Pass:** no damage, loose strands, contamination, or unauthorized wiring; defects corrected and re-inspected before power.
- ☐ **B3 Confirm relay module and coil supply.** **Qualified electrical/safety person required; manufacturer data required.** Record relay module part number, coil voltage, contact rating, active-LOW/active-HIGH type, and separate 5 V coil supply with common ground. Verify documented 10 kOhm pull-ups from each IN pin to 5 V if required. **Pass:** ratings and actual polarity match approved design; unknown rating or missing required pull-up = do not energize coils.
- ☐ **B4 Trace every load and pin before power.** With a qualified person, trace D10 bulb, D12 fan, D6 humidifier, D5 (humidifier 1 in v20 source; brooder humidifier in README), D7 buzzer, D3 servo, D8/D9/D11 brooder/unused pins, D2 DHT, and LCD/UART/RTC wiring. Record each load nameplate and whether present. **Pass:** every load identified, correctly rated, and physically disconnected or approved off; unknown D5/D8/D9/D11 load must be disconnected. If brooder hardware is absent, mark brooder checks N/A, not PASS.
- ☐ **B5 Inspect DHT sensor and wiring.** Identify the actual sensor marking (DHT11 or DHT22) on D2; verify documented 10 kOhm pull-up to 5 V, stable 5 V, common ground, and short wires. **Pass:** sensor type matches flashed firmware (`arduino-v20-stable` compiles DHT22) and wiring matches the approved diagram; mismatch = FAIL/stop until corrected.
- ☐ **B6 Inspect servo/turner mechanics.** **Qualified electrical/safety person required; manufacturer data required.** Verify D3 servo supply and stall/peak current against the PSU budget, linkage clearance, and approved park/travel range. Confirm whether position feedback or limit switches exist; reviewed source has no feedback. **Pass:** no binding, wiring clear, budget approved; unknown limit: record actual value / engineering approval required; otherwise keep linkage disconnected.
- ☐ **B7 Inspect UART/RTC/ESP32 interface.** **Qualified electrical/safety person required.** Verify common ground, ESP32 GPIO17 to Uno A0, Uno A3 through the documented 1 kOhm/2 kOhm divider to ESP32 GPIO16, 3.3 V-safe RX levels, and DS1307 GPIO21/22 with compatible pull-ups. **Pass:** wiring matches approved diagram and no 5 V is applied to a 3.3 V-only ESP32 pin; any doubt = stop.
- ☐ **B8 Check unpowered continuity and shorts.** **Qualified electrical/safety person required.** Measure 5 V, 3.3 V, 12 V, and relay-coil rails to ground, connector polarity, fuse continuity, and load isolation. **Pass:** no unintended short or reverse polarity; values within manufacturer/engineering-approved limits; unknown limit: record actual value / engineering approval required.
- ☐ **B9 Inspect humidifier containment dry.** Inspect reservoir, tubing, seals, drip path, and separation from electronics without adding water. **Pass:** no visible damage or condensation path toward boards; **qualified electrical/safety person approval required** for any wet test. If not approved, do not use water.

### 3. Power-Up With Heater Disconnected or Dummy Load (C1-C6)

- ☐ **C1 Reconfirm safe test setup.** **Qualified electrical/safety person approval required.** Heater physically disconnected/locked out; high-power fan/humidifier disconnected; approved current-limited SELV dummy loads or indicators on relay contacts. **Pass:** no real heater or mains load can energize; current limits recorded with engineering approval.
- ☐ **C2 Energize logic and relay coils only and record baseline.** Apply approved supply while high-power loads remain disconnected; record voltage and quiescent current. **Pass:** no smoke, odor, abnormal heat, or resets; rails within manufacturer limits; unknown limit: record actual value / engineering approval required.
- ☐ **C3 Observe boot/reset relay state.** Monitor each relay IN pin, indicator, and dummy load through power-on, Uno reset, and ESP32 reset. **Pass:** every relay/load remains OFF and no chatter occurs; any flicker/ON/glitch from active-LOW boot ordering or floating inputs = FAIL critical.
- ☐ **C4 Verify v20 humidifier boot behavior.** Observe D5 and D6 immediately after Uno boot. **Pass:** humidifier channels stay OFF. Known `arduino-v20-stable` source starts D6 ON after its startup delay; if observed ON, record FAIL and keep the load disconnected.
- ☐ **C5 Check rails and grounds under load.** **Qualified electrical/safety person required.** Measure Uno 5 V, ESP32 3.3 V, relay-coil 5 V, and common-ground integrity; check ripple/drop against manufacturer limits. **Pass:** all within approved limits with no brownout/reset; unknown limit: record actual value / engineering approval required.
- ☐ **C6 Repeat boot/reset and dummy switching.** Repeat power cycles/resets (record count) and verify each approved dummy load only changes when commanded. **Pass:** outputs stay OFF by default and switch only to the expected state; intermittent glitches or inability to command safely = FAIL/NOT VERIFIED. Do not improvise undocumented commands or firmware.

### 4. Sensor Checks (D1-D4)

- ☐ **D1 Read live sensor with heater disconnected.** Apply power to the DHT circuit in the approved setup; confirm serial/LCD output shows numeric temperature and humidity, not NaN or a default. **Pass:** sensor responds with plausible live values; no response or DHT22 ERROR! = FAIL for the normal path until wiring/type is corrected.
- ☐ **D2 Compare against calibrated reference.** Place a calibrated thermometer/hygrometer beside the DHT after stabilization; record actual and reference values, instrument IDs, and time. **Pass:** both values within manufacturer/engineering-approved tolerance; unknown tolerance: record actual value / engineering approval required; no invented acceptance limit.
- ☐ **D3 Verify update rate and display.** Observe serial and LCD over at least three updates; record interval. Reviewed v20 source configures a 4 s sensor interval. **Pass:** readings update at the configured nominal interval, LCD line 0 shows CHICKEN D1/21 for the v20 image, line 1 shows live values or explicit error, and serial prints Temperature:/Humidity:; frozen, cached, or fabricated values = FAIL. For any other firmware, record its expected banner/display instead.
- ☐ **D4 Verify humidity response without condensation damage.** Use only an approved safe reference or humidity stimulus; do not exceed DHT manufacturer limits or expose boards to condensation. **Pass:** reading changes in the correct direction and recovers; actual values recorded. If no approved stimulus exists, mark response NOT VERIFIED; temperature-only pass does not validate humidity.

### 5. Relay, Actuator, and Buzzer Checks (E1-E6)

- ☐ **E1 Verify channel mapping and polarity.** **Qualified electrical/safety person required.** Measure relay IN levels and contact states with coil supply on and approved dummy loads; confirm D10/D12/D6/D5/D7 and D8/D9/D11 mapping and active-LOW behavior. **Pass:** only the commanded channel changes, polarity matches hardware/config, and no cross-channel activation occurs; mismatch = FAIL until corrected.
- ☐ **E2 Test bulb channel with dummy load only.** Verify D10 remains OFF in safe state and changes only under an approved temperature-control test; do not connect the heater. **Pass:** no chatter, no stuck ON; if there is no safe way to command ON/OFF using flashed firmware, mark functional switching NOT VERIFIED rather than changing firmware.
- ☐ **E3 Test fan channel and operation.** Observe D12 at boot and, if practical, over one configured 10-minute fan cycle. **Pass:** fan is OFF when not commanded, turns ON only for the approved interval, and stops cleanly; reviewed v20 source may pulse ON then OFF immediately, so pulsing = FAIL if sustained circulation is required, otherwise record actual value / engineering approval required; unobserved cycle = NOT VERIFIED.
- ☐ **E4 Test humidifier channels with dummy/empty setup.** Verify D5 stays OFF in v20 (`HUMIDIFIER1_ENABLED = false`) and D6 is OFF at boot and only ON under approved control. **Pass:** both channels off unless approved demand; known v20 boots D6 ON and uses a fixed 20 min ON / 5 min OFF cycle, so either observed = FAIL critical. D5 ON = FAIL unless approved configuration.
- ☐ **E5 Test buzzer under current-limited conditions.** Verify D7 is silent at boot/normal state and sounds during alarm only; confirm active-HIGH/active-LOW matches config (`BUZZER_ACTIVE_HIGH true` in v20). **Pass:** correct response and no continuous tone; documented polarity conflict, constant tone, or stuck buzzer = FAIL.
- ☐ **E6 Check off-state and thermal behavior.** Confirm all relay outputs/loads are de-energized when commanded OFF and inspect relay, PSU, and dummy-load temperature after the approved test duration. **Pass:** no leakage/ON state, no excess heat, odor, or discoloration; manufacturer limits apply; unknown limit: record actual value / engineering approval required.

### 6. Servo and Turner Checks (F1-F4)

- ☐ **F1 Prepare safe mechanical test.** **Qualified electrical/safety person required; manufacturer data required.** Confirm D3 servo supply and peak/stall budget, remove eggs/tray, and clear or disconnect linkage. **Pass:** approved current-limited supply, travel limits known, no binding; unknown current/limit: record actual value / engineering approval required; otherwise do not power servo.
- ☐ **F2 Observe boot homing.** With approved supply, power the Uno and record servo motion. v20 attaches D3 and commands a 90-degree home at boot; verify 90 degrees is the approved safe park position. **Pass:** motion stays within approved travel and settles without stall, buzz, or reset; sudden sweep outside approved range or board reset = FAIL, de-energize.
- ☐ **F3 Confirm park vs automatic turning.** Record whether the servo stays parked or performs scheduled turns over a documented observation window. v20 source has no turning schedule; advanced-branch code includes turning and bench overrides. **Pass:** behavior matches the approved operating requirement with firmware hash identified; turning required but none observed = FAIL; unexpected movement = FAIL.
- ☐ **F4 Verify position feedback and end-stop evidence.** Inspect for limit switches or position sensor and confirm how completed turns are proven. **Pass:** feedback/evidence exists and triggers within approved travel; reviewed source has no servo feedback, so command-only movement cannot pass closed-loop or turn-completion checks. If feedback is required, mark NOT VERIFIED until hardware/evidence exists.

### 7. RTC, UART, ESP32, and Cloud Path Checks (G1-G7)

- ☐ **G1 Confirm flashed ESP32 and Uno firmware.** Use read-only identification; do not flash. Record whether ESP32 runs v2, legacy sketch, or unknown. **Pass:** board identities match recorded hashes; because the v2 README says source-only/not flashed, unverified v2 = NOT VERIFIED, not assumed. A legacy board has no v2 pass.
- ☐ **G2 Check DS1307 RTC and time source.** **Qualified electrical/safety person required for I2C level check.** Verify RTC power/battery, pull-up voltage compatibility with ESP32, and reported time. **Pass:** valid time reaches Uno as RTC frames with no fabricated clock; missing/invalid RTC yields explicit RTCERR/stale indication and does not trigger schedules; otherwise NOT VERIFIED.
- ☐ **G3 Test Uno-ESP32 UART electrical and protocol link.** **Qualified electrical/safety person required.** Verify common ground first, then TX/RX paths, divider, and 3.3 V-safe levels; capture at 9600 8N1. **Pass:** valid `{"t1":...,"h1":...}` from Uno and RTC frames to Uno, with no clipping or 5 V on ESP32 pins. Bench reports ESP32 v2 lines=0; if reproduced, record FAIL for this path and the measured cause; do not claim v2 UART works.
- ☐ **G4 Validate bench bridge fallback separately.** Exercise `tools/bench/forward-uno-to-test.ps1` only under an approved TEST procedure; compare forwarded values and timestamps with local Uno serial. **Pass:** only real readings forwarded, values match local serial, TEST target confirmed, and no secrets printed/logged. A bridge pass does not close G3; if not exercised, NOT VERIFIED.
- ☐ **G5 Check ESP32 v2 provisioning/status without exposing secrets.** Only if v2 is confirmed flashed: open USB console at 115200 and check `WIFI?`, `PROV?`, `STATUS`, `POLL`. **Pass:** WiFi and plausible clock reported, settings poll succeeds, and no device key, anon key, or WiFi password is printed/displayed. If firmware is legacy or unknown, mark v2 provisioning NOT VERIFIED; do not run `FACTORY` without approval.
- ☐ **G6 Correlate local readings with TEST ingest.** Authorized tester compares live Uno serial temperature/humidity and timestamps with TEST device readings for the same device/batch; record values, latency, and clock status. **Pass:** values and timestamps match within manufacturer/engineering-approved tolerance and source is identified (ESP32 or bench bridge); fabricated/default values, wrong batch, or live-looking stale data = FAIL. Production is out of scope.
- ☐ **G7 Test network loss and recovery.** On TEST only, interrupt upstream internet/WiFi by an approved method while local control runs with dummy loads. **Pass:** Uno local behavior is unchanged; ESP32 reports loss/queues/retries without toggling outputs or inventing timestamps; restore and verify recovery and visible stale status; any actuator toggle or silent fabricated data = FAIL.

### 8. Fault-Injection and Recovery Checks (H1-H8)

- ☐ **H1 Force DHT failure with heater disconnected/dummy.** Power off, disconnect DHT or use an approved fault harness, then power/reprobe. **Pass:** LCD/serial show sensor error, buzzer alarms, bulb/heater/humidifier/fan stay OFF or in an approved safe state, and no temperature/humidity is published. Known v20 forces D10 bulb ON; advanced branch bench overrides (`FAULT_KEEP_BULB_HUMIDIFIER_ON`, `FORCE_HUMIDIFIER_FAN_ON`) can force outputs ON. Any heater, humidifier, or fan ON = FAIL critical, stop.
- ☐ **H2 Test invalid/out-of-range reading safely.** Use an approved sensor simulator or fault harness only; do not overheat the sensor. **Pass:** same safe state as H1, no fabricated value, no heat restart until a valid reading returns; if not safely testable, NOT VERIFIED.
- ☐ **H3 Interrupt power/reset during active dummy state.** With only dummy/current-limited loads and an approved active state established if possible, trigger Uno reset, ESP32 reset, and combined power loss. **Pass:** all outputs go OFF and remain OFF through reset/restart; no fan twitch, relay chatter, or automatic heat/humidifier restart. Known v20 humidifier boot-ON and active-LOW glitches = FAIL if observed.
- ☐ **H4 Verify independent over-temperature cutoff operation.** **Qualified electrical/safety person required.** Test cutoff independence and trip/reset using a manufacturer-approved isolated method; do not use eggs or an unattended real heater. **Pass:** cutoff removes heater power independent of firmware at the approved trip point and resets safely; record actual trip value and approval. Unknown threshold: record actual value / engineering approval required; untested = NOT VERIFIED and no heater operation.
- ☐ **H5 Verify watchdog/hang behavior.** Confirm from source and physical reset behavior whether a watchdog is enabled; reviewed firmware has none. **Pass:** documented hang/reset recovery returns outputs to safe OFF state; absence of a watchdog is an open gap and must be recorded NOT VERIFIED, not PASS. Perform any induced-hang test only under an approved procedure with dummy loads.
- ☐ **H6 Simulate UART/ESP32 loss.** With heater disconnected/dummy, interrupt UART or ESP32 power using an approved harness. **Pass:** Uno local control remains safe and outputs do not change unexpectedly; ESP32/UI shows lines=0 or stale/unavailable, no fabricated readings, and link recovers on restore. Any safety change or crash = FAIL.
- ☐ **H7 Test cloud/auth failure fail-closed behavior.** If v2 is fitted, test invalid credential and network outage on TEST; never print secrets. **Pass:** failed auth (401/403/409 or network error) does not overwrite stored identity/config, logs do not leak keys/passwords, and readings become queued or visibly stale without invented values. Otherwise NOT VERIFIED.
- ☐ **H8 Verify recovery and clear state.** Restore sensor, UART, network, and approved supply; reboot and repeat the normal reading check. **Pass:** valid readings resume, alarms clear, and outputs return only to approved safe operation; stuck ON/OFF, latched alarm, stale data shown as live, or automatic heat resume without approval = FAIL.
- ☐ **H9 Verify brooder explicit activation.** With brooder loads disconnected or on approved dummy loads, confirm the brooder cannot energize automatically from incubation day, hatch date, batch completion, reset, or boot. **Pass:** brooder requires explicit operator activation only; no automatic brooder start is observed. If brooder hardware/control is absent, mark N/A with evidence.

### 9. Final Evidence and Sign-Off (I1-I5)

**Evidence header** (complete once per test session)

| Field | Entry |
| --- | --- |
| Date and session ID | |
| Tester and role | |
| Board IDs (Uno / ESP32 / harness) | |
| Firmware hash and source commit (Uno / ESP32) | |
| Instruments (ID, calibration/check date) | |
| Supply/load IDs and ratings | |
| Qualified electrical/safety person | |
| Physical safety approval authority | Mary Charlyn Aguirre (owner-designated) |
| Safety approval date / evidence reference / approval status | Pending / not signed |

**Result log:** add one row per check ID.

| Check ID | Instrument / reference | Result | Actual value / notes |
| --- | --- | --- | --- |
| | | PASS / FAIL / NOT VERIFIED / N/A | |
| | | | |

**Open conflict closure:**

| Conflict or hazard | Observed evidence | Disposition / owner |
| --- | --- | --- |
| v20 DHT failure forces bulb ON despite OFF banner | | |
| Advanced branch bench overrides force heater/humidifier/fan ON | | |
| v20 humidifier ON at boot; relay boot glitches | | |
| Brooder auto-start or activation without explicit operator action | | |
| Relay/buzzer polarity conflicts | | |
| DHT11 vs DHT22; unknown D5/D8/D9/D11 loads; brooder existence unconfirmed | | |
| 12 V 2 A (24 W) supply vs 25 W bulbs | | |
| Servo parks vs turns; no position feedback | | |
| ESP32 v2 source-only/not flashed conflict; UART lines=0; bench bridge fallback | | |
| No watchdog; no independent over-temperature cutoff | | |

- ☐ **I1 Complete evidence.** Every check A1-H9 has PASS, FAIL, NOT VERIFIED, NOT INSTALLED, or N/A, with instrument, actual value, and notes; blank or assumed results are incomplete. **Pass:** log complete, photos/captures labelled, secrets redacted.
- ☐ **I2 Close or carry forward every conflict.** Every row above is Closed with evidence or Open/Blocked with owner and next action. **Pass:** no critical hazard remains open for a PASS disposition; unresolved items are explicitly listed.
- ☐ **I3 Sign-off by tester.** Tester confirms all observations were direct, no results were fabricated, and no eggs or real heater were used. **Pass:** name, signature, and date recorded.
- ☐ **I4 Independent approvals.** Mary Charlyn Aguirre (owner-designated physical safety approval authority) signs off independent over-temperature protection and heater-connected physical test acceptance; record date, evidence reference, and approval status. A qualified electrical/safety person signs power/mains/cutoff/load-switching safety; the engineering owner signs power budget, thresholds, firmware acceptance, and any unknown limit. **Pass:** all required signatures plus Mary's recorded approval (date/evidence/status) present, or overall disposition is FAIL/NOT VERIFIED.
- ☐ **I5 Final disposition.** Select one overall result: PASS only if all required checks pass and no critical hazard or blocking conflict remains; FAIL if any critical hazard or unsafe behavior was observed; NOT VERIFIED if any required check lacks safe access, instrument, approved firmware, or data. **Pass:** one disposition selected with evidence; Part A does not authorize egg incubation, real heater operation, production access, flashing, or fabricated readings.

## Part B - Hardware Checklist

**Purpose:** Inventory and acceptance checklist for SmartHatch incubator and brooder hardware before Phase 2/3. It covers the Phase 1 candidates: `arduino-v20-stable` (reported final flashed Uno), `arduino-smarthatch` (advanced Uno source), legacy `SmartHatch_Uno` and `SmartHatch_Combined`, `esp32-smarthatch-v2`, and legacy `esp32-smarthatch`.

**Evidence rule:** For every item, attach a dated photo, nameplate photo, serial/boot log, measurement, or signed note. Where evidence is missing, write NOT VERIFIED. Every uncertain item is marked "confirm physically / record actual value"; never copy passwords, device keys, or Wi-Fi credentials into this checklist.

### 1. Board and firmware identity

- ☐ Record Uno physical identity: board model/revision, ATmega328P marking (per docs), genuine/clone, USB-serial chip, serial port, and cable. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Identify the exact Uno image: source folder, git commit, SHA-256, boot banner, LCD first line, flash date, and operator. Candidates conflict: `arduino-v20-stable` (README says final flashed; D5 disabled), `arduino-smarthatch` (CFG/turning/EEPROM; snapshot source enables D5 and bench overrides), legacy `SmartHatch_Uno` and `SmartHatch_Combined` (DHT11). Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Verify D5 and bench-override state: snapshot `arduino-smarthatch` source sets `HUMIDIFIER1_ENABLED=true`, `FAULT_KEEP_BULB_HUMIDIFIER_ON=true`, and `FORCE_HUMIDIFIER_FAN_ON=true`, while the v2 README documents the bench override as committed. Verify actual flashed behavior; do not assume. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Record ESP32 physical identity: devkit model/revision, antenna type, flash/RAM, USB-serial chip, MAC, and enclosure. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Identify the exact ESP32 image: v2 README says source-only, not flashed or physically verified; top-level README says v2 flashed and provisioned. Capture banner/version, build hash, NVS state (set/missing only), flash date, and operator. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Record any legacy or extra modules present (HC-05 Bluetooth, spare boards, shields) and whether connected. Actual value / evidence (confirm physically / record actual value): ____.

### 2. Power supply, regulators, grounding, and ratings

- ☐ List every supply: mains adapter(s), the listed 12 V 2 A (24 W) adapter, separate 5 V relay/servo supply if present, USB supplies, and batteries. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Check 12 V 2 A versus listed 25 W bulbs: 24 W cannot be assumed to carry a 25 W bulb plus other loads. Confirm actual bulb V/W and dedicated supply path; do not power until the budget is accepted. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Record regulators and rails: Uno 5 V/3.3 V/VIN limits, ESP32 3.3 V regulator and brownout history, relay coil rail (JD-VCC), servo rail, and LCD backlight. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Verify grounding: common ground among Uno, ESP32, relay module, servo supply, and logic supply; measure continuity and check for ground loops; record wire size and points. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Record fusing, supply switch/disconnect, strain relief, protective earthing if present, creepage/isolation barriers, and wire ratings. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Measure loaded voltages/ripple and peak current at idle, relay switching, servo move, and ESP32 Wi-Fi transmit; log brownout/reset behavior. Actual value / evidence (confirm physically / record actual value): ____.

| Rail or load | Rating to verify | Actual value / evidence (confirm physically / record actual value) |
| --- | --- | --- |
| Main supply input | Voltage/frequency or DC polarity, connector, fuse, earth/return | |
| 12 V / bulb rail | Supply label, actual bulb V/W | |
| 5 V relay coils (JD-VCC) | Separate supply A/W, isolation jumper | |
| 5 V logic / sensors / LCD | Source, current, voltage at load | |
| Servo rail | Listed separate 5 V 2-3 A; peak/stall current | |
| ESP32 rail | Stable 5 V input, 3.3 V regulator, brownout | |

### 3. Uno pin-by-pin inventory

- ☐ Inspect the board and terminals for every row below; source role does not prove hardware is populated. Actual value / evidence (confirm physically / record actual value): ____.

| Pin | Firmware role(s) to verify | Populated? Actual wiring / evidence (confirm physically / record actual value) |
| --- | --- | --- |
| D2 | Incubator sensor data: DHT22 (v20/advanced) or DHT11 (legacy) | |
| D3 | Servo egg turner; angle conflict 45/90/135 versus 0/90/180 | |
| D4 | Brooder DHT11 sensor (legacy only); unused in v20/advanced | |
| D5 | Humidifier 1 relay: disabled in v20-stable; advanced snapshot enabled/override; legacy brooder humidifier | |
| D6 | Incubator humidifier relay | |
| D7 | Buzzer; source active HIGH; verify buzzer/module type and drive | |
| D8 | Brooder buzzer (legacy only) | |
| D9 | Exhaust/intake relay (legacy only) | |
| D10 | Incubator bulb relay | |
| D11 | Brooder bulb relay (legacy only) | |
| D12 | Incubator fan relay | |
| A0 | SoftwareSerial RX from ESP32 GPIO17 | |
| A3 | SoftwareSerial TX via 1 kOhm/2 kOhm divider to ESP32 GPIO16 | |
| A4 | I2C SDA to LCD backpack | |
| A5 | I2C SCL to LCD backpack | |

- ☐ Confirm D0/D1 (USB serial) are not wired to external loads, and A0/A3 SoftwareSerial use does not conflict with programming/debug. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Inspect solder joints, headers, jumper wires, screw terminals, and unconnected wires; photograph both board sides. Actual value / evidence (confirm physically / record actual value): ____.

### 4. Sensors

- ☐ Identify the D2 sensor: DHT22 in v20/advanced versus DHT11 in legacy. Record brand, model/marking, lot, and photo; do not assume. Actual value / photo / evidence (confirm physically / record actual value): ____.
- ☐ Verify the pull-up: 10 kOhm from D2 to 5 V is listed in README. Confirm actual resistor value/rail, cable length, shielding, and connector. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Record placement: near eggs in moving air, away from heater, humidifier mist, water, and walls; note probe mounting, radiation effects, and condensation risk. Actual value / photo / evidence (confirm physically / record actual value): ____.
- ☐ Calibrate against a reference thermometer/hygrometer at ambient, target (about 37-38 degC, 50-70 % RH), and high-humidity points; record date, reference ID, deviation, and drift. Firmware has no calibration offset. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Brooder sensor if present at D4: model (DHT11 per legacy), pull-up, placement, and calibration; if absent mark N/A and disconnected. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Fail test: open D2 (and D4 if present); record readings, buzzer, LCD, relay states, and recovery. Note v20 source forces bulb ON on DHT failure while its banner says bulb OFF. Actual value / evidence (confirm physically / record actual value): ____.

### 5. Relays, loads, isolation, and protection

- ☐ Inventory relay modules/channels: count, coil voltage, contact rating, model, and manufacturer data. Docs reference 4-channel and 2-channel boards and a single humidifier relay; confirm actual. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Verify polarity per channel: active-LOW is assumed in source/docs, not proven. Bench-test relay IN pins and record ON/OFF truth table, input threshold, and current. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Verify isolation/protection: optocoupler or separate JD-VCC jumper, 10 kOhm IN-to-5 V pull-ups, common ground, coil flyback diodes, load-appropriate snubber/varistor, fuse, and enclosure. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Test fail states at power-up, reset, Uno unpowered, ESP32 unpowered, and USB-only: all loads must stay OFF; record buzz, chatter, or false-on. Actual value / evidence (confirm physically / record actual value): ____.

| Load / relay | Nameplate actual (V, W/A, type) | Contact rating and protection / evidence (confirm physically / record actual value) |
| --- | --- | --- |
| Incubator bulb, D10 | Listed 25 W; confirm actual | |
| Incubator humidifier, D6 | | |
| Humidifier 1, D5 | Only if enabled | |
| Incubator fan, D12 | | |
| Brooder loads, D5/D9/D11 | Only if brooder exists | |

### 6. Actuators, chamber, user inputs, and indicators

- ☐ Incubator chamber/turning mechanism: cabinet, lid/door, insulation, egg tray, servo linkage, airflow path, and cable entry; record condition and photos. Actual value / photo / evidence (confirm physically / record actual value): ____.
- ☐ Incubator fan (D12): presence, AC/DC, model, airflow, guard, mounting, inrush, and run current. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Humidifier (D6, D5 if used): type, voltage/power, reservoir, low-water protection, mist path, condensation risk, and relay rating. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Buzzer (D7; D8 if legacy brooder): active/passive, voltage/current, driver transistor/MOSFET or direct pin, and sound level. Source is active HIGH; docs mention active-LOW relay modules, so verify actual buzzer wiring. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Servo (D3): model/torque, linkage, end stops, and safe angles; resolve 45/90/135 versus 0/90/180 before attaching eggs. Verify separate supply, common ground, peak/stall current, and home/detach behavior. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ LCD: actual size (16x2 versus possible 20x4), I2C address (0x27 or 0x3F), backpack, contrast/backlight, cable, and legibility at temperature. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ User inputs/indicators: record every physical switch, fuse, LED, ESP32 GPIO0 BOOT button (5 s hold), GPIO2 status LED, and any emergency stop, door switch, or alarm indicator; do not assume presence. Actual value / evidence (confirm physically / record actual value): ____.

### 7. ESP32 board, provisioning, RTC, and UART

| ESP32 pin | Use to verify | Actual wiring / evidence (confirm physically / record actual value) |
| --- | --- | --- |
| GPIO21 / GPIO22 | I2C SDA/SCL to DS1307 (RTC may be absent) | |
| GPIO16 / GPIO17 | UART2 RX/TX to Uno A3/A0 | |
| GPIO2 | Status LED, active high | |
| GPIO0 | BOOT button, active low, 5 s hold | |
| 5 V / 3V3 / GND | Supply and common ground | |

- ☐ Board/antenna/power: devkit model, PCB or whip antenna, RF range, enclosure clearance, and stable supply; record brownout/reset during Wi-Fi join. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Provisioning: confirm setup AP `SmartHatch-XXXX` at `http://192.168.4.1/` and USB serial at 115200 (`WIFI,...` and `PROV,...`). Record NVS namespace `smarthatch` fields as set/missing only (never secrets), portal timeout/button behavior, and recovery via `RESET`/`FACTORY`. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Clock/RTC: verify DS1307 presence on GPIO21/22, address, battery, and timekeeping; verify SNTP source and clock_status; test Wi-Fi loss and reboot to see whether local day/turning works without NTP/RTC. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ UART: verify GPIO16/17 wiring, 1 kOhm/2 kOhm divider on Uno A3 to GPIO16, 5 V/3.3 V compatibility, common ground, and 9600 8N1. Capture UART lines > 0 and stable telemetry; current report says lines=0. Actual value / evidence (confirm physically / record actual value): ____.

### 8. Brooder physical hardware

- ☐ Confirm whether a brooder physically exists (chamber, heater/bulb, humidifier, any fan, sensor, buzzer, relays, wiring). Record status as `confirmed_present`, `confirmed_absent`, or `unknown` with evidence; do not assume absence without physical inspection. Record full inventory and photos when present. Owner reports it exists; confirm physically. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Verify explicit operator activation requirement: the brooder must require an explicit operator action and must not start automatically from incubation day, hatch date, batch completion, reset, or boot. Record the physical activation control and the required operator confirmation. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ If present, verify legacy mapping only: D4 DHT11, D5 humidifier relay, D8 buzzer, D9 exhaust/intake, D11 bulb. Compare with installed v20/advanced firmware, where D5 role conflicts and D8/D9/D11 are unused. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Record brooder sensor placement/calibration, load ratings, relay contacts, fusing, separation from incubator, and ventilation. No brooder fan is assigned in candidate firmware; record brooder-fan status as `confirmed_present`, `confirmed_absent`, or `unknown`. Owner reports a dedicated brooder fan exists; confirm identity and mapping physically. If physically installed, record its model, electrical mapping/driver, airflow, and control, and confirm it against firmware. If confirmed absent, mark `confirmed_absent` (NOT INSTALLED) - do not create a fan control without evidence. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Confirm brooder physical status and whether it is included in Phase 2/3 acceptance per the standardization brief; record unpowered/disconnected state and labeling until approved. Actual value / evidence (confirm physically / record actual value): ____.

### 9. Spares, consumables, and missing documentation

- ☐ Record on-hand spares: Uno, ESP32 devkit, DHT22, DHT11 if legacy, relay modules, servo, buzzer, LCD/backpack, USB-serial cables, 5 V supplies, fuses, and 10 kOhm/1 kOhm/2 kOhm resistors. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Record consumables: hookup wire, ferrules, screw terminals, heat-shrink, labels, cable ties, insulation, thermal-rated wire, replacement bulbs/fuses, cleaning/desiccant supplies. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ Record test/calibration equipment: multimeter, clamp meter, reference thermometer/hygrometer, and any insulation tester; include ID and calibration date. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ List missing manufacturer/documentation data: full BOM with part numbers; Uno/ESP32 schematics and wiring diagram; PSU, relay, bulb, humidifier, fan, servo, sensor, LCD, and RTC datasheets; supply isolation/safety review; firmware source/hash/flash records; serial logs; calibration records; photo log; operator manual; fuse/maintenance schedule. Status/owner/due (confirm physically / record actual value): ____.

### 10. Hardware Acceptance Blockers

- ☐ **Independent over-temperature cutoff:** none is documented in candidate firmware/design; confirm physically whether an independent hardware thermostat or thermal fuse exists. Firmware DHT control is not an independent safety layer. If absent, add and prove a hardware cutoff that removes heater power on over-temperature and control failure. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ **Heater/sensor fail-safe:** v20-stable source forces the bulb ON on DHT failure while its banner says bulb OFF; advanced snapshot source has bench overrides forcing bulb, humidifiers, and fan ON. Prove the actual flashed firmware de-energizes the heater on sensor fault, reset, and power loss. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ **Relay polarity, wiring, isolation:** active-LOW is unverified; floating inputs, missing pull-ups, separate 5 V, or common ground can false-trigger relays. Bench-verify every channel and boot/unpowered state, plus flyback/snubber/fusing/supply isolation. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ **Power budget:** listed 12 V 2 A (24 W) versus listed 25 W bulbs is insufficient or unknown; no verified total exists for bulb, humidifier, fan, relay coils, servo peak, and ESP32 Wi-Fi. Complete a measured load budget and supply plan. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ **Sensor identity and calibration:** DHT11 versus DHT22, 5 V/pull-up, placement, condensation, and reference calibration remain unresolved. Record the chosen model and error band; repeat the failure test. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ **Brooder existence and scope:** brooder may not exist; legacy pins conflict with incubator candidates; no brooder fan is defined. Confirm physical status, then confirm scope and any separate acceptance requirements. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ **Firmware and board identity:** flashed images are unproven; D5 state, bench flags, servo angles, and ESP32 v2 flash status conflict across sources/READMEs. Capture boot banners, hashes, photos, and serial logs. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ **UART, RTC, and provisioning:** Uno-ESP32 ground/divider/level compatibility and UART lines > 0 are unresolved; DS1307 may be absent with SNTP as the only time source; provisioning/NVS and Wi-Fi-loss behavior need evidence. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ **Display and alarm:** LCD size/address (16x2 versus 20x4, 0x27 versus 0x3F) and buzzer polarity/drive/audibility are unverified. Confirm and test both. Actual value / evidence (confirm physically / record actual value): ____.
- ☐ **Documentation and approval:** complete BOM, wiring diagram, manufacturer datasheets, safety review, flash/calibration records, and owner sign-off are missing or unlinked. Actual value / evidence (confirm physically / record actual value): ____.

**Phase gate:** Do not energize a live heater, connect eggs, or start Phase 2/3 acceptance while any blocker above remains open.
