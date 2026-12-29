# SmartHatch Hardware Map

- **Status:** Phase 2 contract draft input; hardware facts not physically verified
- **Date:** 2026-12-29
- **Branch:** `phase-2/safety-contract-and-protocol-v1` (based on `main` snapshot `f59a9ac`)
- **Overall physical verification status:** **NOT STARTED** — see `docs/phase-1/PHYSICAL_AND_HARDWARE_CHECKLIST.md`
- **Scope:** Source-level inventory of board, pin, sensor, actuator, power, and bridge facts, with explicit verification status and required evidence. This document authorizes no flashing, wiring change, power-up, or heater-connected operation.

## 1. Status taxonomy

| Status | Meaning | Rule |
| --- | --- | --- |
| `VERIFIED` | Directly observed or measured on the physical unit, recorded with evidence (photo, measurement, serial log, instrument ID, tester/date). | Only this status may be used as physical design evidence. None is claimed in this draft unless explicitly recorded from a completed checklist item. |
| `OWNER_REPORTED` | Reported by the owner as existing/true, without physical observation recorded. | Useful for product scope; never sufficient for pin mapping, polarity, rating, threshold, or safety acceptance. |
| `SOURCE_ONLY_UNVERIFIED` | Present in repository source, README, or handoff documents only. | Must not be treated as actual wiring, flashed behavior, or hardware population. |
| `UNKNOWN` | Not established by any reliable source; conflicting or absent information. | Must be investigated and recorded; do not fill by assumption. |

**Evidence rule:** Source constants and symbols do not prove physical hardware. Owner reports and README claims never upgrade to `VERIFIED` without direct checklist evidence. Never record secrets (Wi-Fi passwords, device keys, anon/service keys, `.env` contents).

**1.1 Reading this map**

- Rows describe source-level roles, not proof of physical wiring or board population.
- A pin with no listed row, or with no verified physical evidence, is unassigned for implementation purposes.
- Where sources conflict, the conflict is recorded and no variant is silently preferred.
- Any change from `OWNER_REPORTED` or `SOURCE_ONLY_UNVERIFIED` to `VERIFIED` requires an evidence reference (checklist ID, date, tester, instrument/photo/log).
- Overall physical verification remains **NOT STARTED**; this map is an inventory of open questions, not a hardware acceptance record.

## 2. Board and controller inventory

| Item | Candidate / role | Status | Evidence / blocker |
| --- | --- | --- | --- |
| Arduino Uno (ATmega328P) | Local control and safety authority. Candidate baseline: `docs/firmware/arduino-smarthatch/src/main.cpp`, subject to review and removal of unsafe fault/bench overrides (`FAULT_KEEP_BULB_HUMIDIFIER_ON`, `FORCE_HUMIDIFIER_FAN_ON`; snapshot source also sets `HUMIDIFIER1_ENABLED = true`). | `OWNER_REPORTED` (board exists) / `SOURCE_ONLY_UNVERIFIED` (source/role) / `UNKNOWN` (actual flashed identity) | Checklist A1, A7, B1, G1: record board revision, ATmega328P/USB-serial markings, physical photo, boot banner, LCD first line, firmware hash/source commit. |
| `arduino-v20-stable` | Historical reference only; README names it final flashed Uno, but source has DHT-failure bulb ON, humidifier ON at boot, boot output ordering risk, ignores CFG, text-only USB serial. | `SOURCE_ONLY_UNVERIFIED` (historical) / `UNKNOWN` (whether actually flashed) | Checklist A7, G1; do not treat README wording as safety approval. |
| `SmartHatch_Uno` (legacy) | Historical reference only; DHT11, legacy brooder commands/pins, USB text protocol. | `SOURCE_ONLY_UNVERIFIED` (historical) | Preserve as historical; do not flash or rely on. |
| `SmartHatch_Combined` (legacy) | Historical reference only; DHT11, legacy JSON numeric-ID protocol, unconditional brooder control from boot. | `SOURCE_ONLY_UNVERIFIED` (historical) | Preserve as historical; do not flash or rely on. |
| ESP32 DevKit | Bridge only: telemetry forwarding, settings poll, RTC/time relay, provisioning. Candidate baseline: `docs/firmware/esp32-smarthatch-v2/`, subject to review. | `OWNER_REPORTED` (board exists) / `SOURCE_ONLY_UNVERIFIED` (source) / `UNKNOWN` (actual flashed identity) | Checklist A1, A7, G1, G5: devkit model/revision, antenna, MAC, USB-serial chip, boot banner/version, NVS set/missing only. README conflict: top-level says v2 flashed/provisioned; v2 README says source-only/not flashed. |
| `esp32-smarthatch.ino` (legacy) | Historical reference only; DS1307/UART bridge, legacy `sensor_readings` upload, `setInsecure()`, placeholder credentials in source. | `SOURCE_ONLY_UNVERIFIED` (historical) | Freeze as historical; do not use or expose credentials. |
| HC-05 / extra modules | Historical D01 route, not selected (D41). Presence unknown. | `UNKNOWN` | Checklist B1 records any legacy/extra module present and whether connected. |

**Actual flashed identity for both Uno and ESP32 is unresolved.** Physical read-only identification (no flashing/erasing) is required before any image-specific claim.

## 3. Uno pin and actuator map (source-level roles)

All rows are source-level role claims unless marked otherwise. Pin population, wiring, polarity, and behavior remain **NOT VERIFIED** until checklist evidence exists.

| Pin | Source-level role(s) | Status | Required evidence |
| --- | --- | --- | --- |
| D2 | Incubator temperature/humidity sensor data. `arduino-v20-stable` and `arduino-smarthatch` compile DHT22; legacy `SmartHatch_Uno`/`SmartHatch_Combined` compile DHT11. | `SOURCE_ONLY_UNVERIFIED`; sensor identity conflict | Checklist B5, D1, D2, section 4: read marking (DHT11 vs DHT22), photo, 10 kΩ pull-up/rail, wiring, calibration. |
| D3 | Servo egg turner (PWM). Candidate/v20 use home 90°, sides 45°/135°; legacy Combined uses 0°/90°/180°. No position feedback in reviewed source. | `SOURCE_ONLY_UNVERIFIED`; angle/travel conflict | Checklist B6, F1–F4: servo model, separate supply/common ground, stall/peak current, linkage clearance, approved park/travel, turn evidence, whether limit switches/feedback exist. |
| D4 | Legacy brooder DHT11 sensor (`SmartHatch_Uno`, `SmartHatch_Combined`); unused in v20/candidate source. | `SOURCE_ONLY_UNVERIFIED`; brooder sensor mapping unconfirmed | Checklist B4, section 4/8: confirm whether a brooder sensor is physically wired and its type/placement/pull-up; do not assume D4. |
| D5 | Conflicting roles: legacy brooder humidifier relay (`SmartHatch_Uno`/`Combined`); `arduino-v20-stable` humidifier 1 with `HUMIDIFIER1_ENABLED = false`; snapshot `arduino-smarthatch` humidifier 1 enabled (`true`) with bench override; README describes D5 as humidifier 1/brooder humidifier; candidate D5 role is TBD. | `UNKNOWN` / conflict | Checklist A8, B4, E1, E4, section 8: physically trace D5 load, confirm presence/rating/polarity, resolve incubator humidifier-1 vs brooder humidifier ownership before any firmware use. |
| D6 | Incubator humidifier relay (active-LOW assumed in source). v20 boots it ON with fixed cycle; advanced uses humidity-band control. | `SOURCE_ONLY_UNVERIFIED`; polarity/load unverified | Checklist B3, B4, C4, E1, E4: trace load/nameplate, relay channel/contact rating, polarity, boot OFF behavior. |
| D7 | Incubator buzzer (`BUZZER_ACTIVE_HIGH = true` in source). | `SOURCE_ONLY_UNVERIFIED`; polarity/drive unverified | Checklist E1, E5, section 6: active/passive type, driver transistor/MOSFET or direct drive, voltage/current, audibility, boot silence. |
| D8 | Legacy brooder buzzer (`SmartHatch_Uno`, `Combined`); unused in v20/candidate. | `SOURCE_ONLY_UNVERIFIED`; physical presence `UNKNOWN` | Checklist B4, section 8: confirm whether physically populated and its role. |
| D9 | Legacy exhaust/intake relay (`SmartHatch_Uno`, `Combined`); unused in v20/candidate. | `SOURCE_ONLY_UNVERIFIED`; physical load `UNKNOWN` | Checklist B4, E1, section 8: confirm population/load/rating or confirm absent. |
| D10 | Incubator bulb/heater relay (active-LOW assumed in source). Heater-connected operation blocked pending independent cutoff and approvals. | `SOURCE_ONLY_UNVERIFIED`; heater safety unverified | Checklist A3, A6, B4, E2, H1–H4: nameplate V/W, relay contact rating, polarity, independent cutoff, safe boot/fault behavior. Never energize real heater without Gate G2. |
| D11 | Legacy brooder bulb/heater relay (`SmartHatch_Uno`, `Combined`); unused in v20/candidate. | `SOURCE_ONLY_UNVERIFIED`; physical load `UNKNOWN` | Checklist B4, section 8: confirm population, load rating, cutoff/fault behavior if a brooder heater exists. |
| D12 | Incubator fan relay (active-LOW assumed in source); `arduino-smarthatch` header also labels it "exhaust fan" while other code treats it as circulation fan. | `SOURCE_ONLY_UNVERIFIED`; role naming ambiguity | Checklist B4, E1, E3, section 6: confirm actual fan model/airflow/rating, relay channel, polarity, boot/off state. |
| A0 | `SoftwareSerial` RX from ESP32 GPIO17 via level-safe wiring (source). | `SOURCE_ONLY_UNVERIFIED` | Checklist B7, G3, section 7: continuity, common ground, 3.3 V/5 V compatibility, captured 9600 8N1 frames. |
| A3 | `SoftwareSerial` TX to ESP32 GPIO16 through documented 1 kΩ/2 kΩ divider (docs). | `SOURCE_ONLY_UNVERIFIED`; UART reported `lines=0` in README bench claim | Checklist B7, G3, section 7: verify divider/node voltages and captured bidirectional traffic; do not claim UART works until observed. |
| A4 / A5 | I2C SDA/SCL to LCD backpack (source; `LiquidCrystal_I2C lcd(0x27, 16, 2)`). | `SOURCE_ONLY_UNVERIFIED`; address/size conflict | Checklist B1/B4, section 6: measure I2C address (0x27 vs 0x3F), LCD size (16x2 vs possible 20x4), backpack, contrast/backlight, cabling. |
| D0 / D1 | USB serial programming/diagnostic (9600 Uno; source). Must not be wired to external loads. | `SOURCE_ONLY_UNVERIFIED` (design constraint) | Checklist B3/section 3: confirm no external loads and no A0/A3 programming conflict. |

### 3.1 Pin and wiring conflict summary

- **D2 sensor type:** DHT22 (v20/candidate) versus DHT11 (legacy) is unresolved; physical marking, pull-up, and calibration must decide.
- **D3 servo range:** 45°/90°/135° (v20/candidate) versus 0°/90°/180° (legacy Combined) is unresolved; mechanical stops and safe park are unverified.
- **D4/D5/D8/D9/D11 legacy brooder mapping:** source-only; physical presence and current role are not established.
- **D5 conflict:** legacy brooder humidifier, v20 humidifier 1 (disabled in source), advanced snapshot humidifier 1 (enabled in source), README humidifier 1/brooder humidifier, and candidate role TBD. Do not enable D5 or treat it as a brooder fan.
- **D12 naming:** source comments call D12 an incubator fan in one place and exhaust fan in another; actual fan identity/airflow is unverified.
- **A0/A3 UART:** divider values and 3.3 V-safe levels are documented source-only; bench README reports `lines=0`, so link operation is not verified.
- **A4/A5 LCD:** address 0x27 and 16x2 size are source defaults only; 0x3F and 20x4 remain possibilities.
- **Brooder fan:** no pin is assigned in any candidate; owner reports it exists, but mapping/driver/ratings/airflow remain `UNKNOWN`.

## 4. Brooder chamber and dedicated brooder fan (owner-reported)

| Item | Status | Known / intended | Not established (must verify before firmware control) |
| --- | --- | --- | --- |
| Brooder chamber | `OWNER_REPORTED` (owner: "yes they all exists", 2026-12-29) | Intended independent chamber with lifecycle/control in product scope; brooder UI delegated to Kath. | Physical inventory: chamber, heater/bulb, humidifier, sensor, buzzer, relays, wiring, fusing, sensor placement/calibration, load ratings, separation/ventilation. Checklist section 8. |
| Dedicated brooder fan | `OWNER_REPORTED` | Intended product capability: independent brooder fan control. | Model, AC/DC, voltage/power/inrush/run current, driver/relay channel, pin assignment, polarity, airflow direction/operation, guard/mounting. **No brooder fan pin is assigned**; legacy D5/D9/D11 roles are source-only and conflict with candidate incubator pins. |
| Brooder lifecycle control | `SOURCE_ONLY_UNVERIFIED` (legacy sketches only); candidate has no brooder implementation | Explicit operator activation; independent chamber lifecycle; no auto-start. | Physical activation control/confirmation; backend/frontend persistence scope pending; checklist H9. |
| Brooder safety protection | `UNKNOWN` | Same safety principles as incubator; heater must never energize on invalid/missing/stale reading. | Independent over-temperature protection for brooder heater if present; relay ratings; simultaneous-operation power/interlock policy; checklist section 8 and `SAFETY_REQUIREMENTS.md` TBD-06/TBD-07. |

Physical status per checklist: record `confirmed_present`, `confirmed_absent`, or `unknown` with evidence. Owner report is context, not physical confirmation.

**4.1 Brooder fan control gate**

- Design may reserve a logical brooder-fan capability, but no physical Uno/ESP32 pin may be declared for it from this map.
- Before firmware control: identify fan model/rating, relay or driver channel, pin, polarity, supply path, airflow direction, guard/mounting, and interaction with incubator loads.
- If the fan is confirmed absent, record `confirmed_absent` (NOT INSTALLED), do not create a control output, and update the product scope with the owner.
- If the fan's shared supply/interlock relationship with the incubator is unknown, simultaneous operation remains blocked (checklist A5/H9, `SAFETY_REQUIREMENTS.md` TBD-07).

## 5. Power and electrical (all unverified)

| Item | Current information | Status | Required evidence / blocker |
| --- | --- | --- | --- |
| Main 12 V supply | Listed as 12 V 2 A (24 W) in project/hardware context. | `OWNER_REPORTED` / `UNKNOWN` actual nameplate | Checklist A4, A5, B2, B8, section 2: photograph nameplate, polarity, fuse, earth/return, measured voltage/ripple. |
| Incubator/brooder bulbs | Listed as 25 W bulbs (v20/legacy D10/D11). 24 W supply < 25 W bulb alone. | `OWNER_REPORTED` / `SOURCE_ONLY_UNVERIFIED`; conflict | Checklist A5, B2, B4, section 5: actual bulb V/W/type nameplate, dedicated supply path, measured peak budget. |
| Relay module(s) | Docs reference 4-channel and 2-channel boards plus a single humidifier relay; source assumes active-LOW. | `SOURCE_ONLY_UNVERIFIED`; actual inventory/ratings `UNKNOWN` | Checklist B3, E1, section 5: model/part number, coil voltage, contact rating, channel count, active-LOW/HIGH truth table, input thresholds/current, flyback/snubber, isolation (JD-VCC/optocoupler). |
| Relay/servo 5 V supply | Docs/list mention separate 5 V supply for relay coils and servo (listed 5 V 2–3 A for servo appears in checklist table). | `UNKNOWN` / `OWNER_REPORTED` only | Checklist B6, C2, C5, section 2: actual supply presence, rating, shared/separate rails, measured voltage/ripple/peak currents, common ground. |
| Common ground / grounding | Required across Uno, ESP32, relay module, servo/logic supply per docs. | `SOURCE_ONLY_UNVERIFIED` | Checklist B7, B8, C5, section 2: continuity measurement, wire sizes/points, ground-loop check. |
| Fusing, isolation, mains safety | No verified hardware protection documented. | `UNKNOWN` | Checklist A4, B2, B3, B8, section 5: earth/PE, fuse, mains terminals/insulation, creepage/clearance, separation of mains/12 V/logic, strain relief, enclosure. Qualified electrical/safety person required. |
| Logic rails / regulators | Uno 5 V, ESP32 3.3 V, USB supplies, LCD backlight; brownout/reset under Wi-Fi/servo load unknown. | `SOURCE_ONLY_UNVERIFIED` | Checklist C2, C5, G1/section 7: measured rails under load, brownout/reset log. |
| Independent over-temperature cutoff | No independent hardware cutoff is documented or verified; firmware thermostat is not independent protection. | `UNKNOWN` / documented gap | Checklist A6, H4, I4: installed device, manufacturer data, trip/reset behavior/limits, qualified review, **Mary Charlyn Aguirre sign-off**. Absence blocks all real heater operation. |
| Incubator humidifier load | D6; type, voltage/power, reservoir, low-water protection, mist path/condensation risk unknown. | `SOURCE_ONLY_UNVERIFIED` / `UNKNOWN` | Checklist B9, B4, E4, section 6: nameplate/rating, relay contact adequacy, dry containment inspection, safe dummy test. |
| Incubator fan load | D12; AC/DC, model, airflow, inrush/run current, guard/mounting unknown; D9 legacy exhaust role disconnected from candidate. | `SOURCE_ONLY_UNVERIFIED` / `UNKNOWN` | Checklist B4, E1, E3, section 6: actual fan nameplate/measurement, channel mapping, polarity, boot/off state, operation window. |
| Servo load | D3; model/torque, linkage, stall current, separate supply, common ground, end stops/feedback unknown. | `SOURCE_ONLY_UNVERIFIED` / `UNKNOWN` | Checklist B6, F1–F4, section 6: supply budget measurement, approved travel, homing, no binding/stall. |
| Brooder loads | Owner reports brooder chamber and dedicated fan exist; legacy sketches map bulb D11, humidifier D5, exhaust D9, buzzer D8; candidate has no brooder outputs. | `OWNER_REPORTED` (existence) / `SOURCE_ONLY_UNVERIFIED` (legacy pins) / `UNKNOWN` (actual loads/mapping) | Checklist B4, section 8, H9: full brooder inventory, photos, nameplates, wiring, relay channels, independent protection if heated. |
| USB and programming supplies | Uno USB, ESP32 USB, possible separate 5 V logic/servo supplies; backfeed/isolation behavior unknown. | `UNKNOWN` | Checklist C2, C5, section 2: record all supplies and whether USB-only/PSU-only/both are used; check for backfeed and brownout. |

## 6. Sensors, display, buzzer, servo, RTC, UART, provisioning, and storage

| Subsystem | Source-level facts (unverified) | Status | Required evidence |
| --- | --- | --- | --- |
| Incubator DHT sensor | D2; DHT22 in v20/candidate; DHT11 in legacy; 10 kΩ pull-up to 5 V listed; candidate retries/staleness/plausibility not safety-approved. | `SOURCE_ONLY_UNVERIFIED`; DHT11/22 conflict | B5, D1–D4: marking/photo, pull-up value/rail, cable, placement, reference calibration, humidity response, failure behavior. |
| Brooder DHT sensor | Legacy only on D4 (DHT11); absent from v20/candidate. | `SOURCE_ONLY_UNVERIFIED`; physical existence/mapping `UNKNOWN` | Section 4/8: confirm sensor presence/type/placement/calibration if brooder uses one; do not assume D4. |
| I2C LCD | A4/A5; `LiquidCrystal_I2C(0x27, 16, 2)` in source; possible 0x3F or 20x4 noted. | `SOURCE_ONLY_UNVERIFIED` | B4/section 6: address scan, size, backpack, contrast/backlight, legibility at temperature. |
| Buzzer(s) | D7 incubator buzzer active-HIGH in source; D8 legacy brooder buzzer. | `SOURCE_ONLY_UNVERIFIED`; drive/audibility unverified | E1, E5/section 6: active/passive, driver circuit, voltage/current, sound level, boot silence, alarm behavior. |
| Servo egg turner | D3; angles 45/90/135 (v20/candidate) vs 0/90/180 (legacy Combined); no position feedback/limit switches in reviewed source; candidate movement cap is source-only. | `SOURCE_ONLY_UNVERIFIED`; mechanical limits/feedback `UNKNOWN` | B6, F1–F4: model/torque, linkage/end stops, approved travel/park, supply/peak/stall current, homing, turn evidence, feedback status. |
| DS1307 RTC | ESP32 GPIO21/22 I2C; source expects DS1307; v2 uses SNTP plus RTC and rejects epochs before 2025-01-01 source constant; battery presence/validity unverified. | `SOURCE_ONLY_UNVERIFIED`; presence `UNKNOWN` | G1, G2, section 7: physical presence/address, battery, pull-ups/3.3 V compatibility, time accuracy, behavior on SNTP/Wi-Fi loss and reboot. |
| Uno↔ESP32 UART | Uno A0/A3 ↔ ESP32 GPIO16/17 at 9600 8N1; 1 kΩ/2 kΩ divider on Uno TX; common ground required; bench README claims `lines=0`. | `SOURCE_ONLY_UNVERIFIED`; link not verified | B7, G3, section 7: electrical levels/divider, continuity/ground, bidirectional capture with `lines>0`, protocol compatibility. |
| ESP32 UART2 / USB / status / button | UART2 RX GPIO16, TX GPIO17; status LED GPIO2 active-HIGH; BOOT button GPIO0 active-LOW 5 s hold; USB serial 115200; provisioning AP `SmartHatch-XXXX` at `192.168.4.1`. | `SOURCE_ONLY_UNVERIFIED` | G1, G5, section 7: verify wiring/pins, LED/button behavior, portal/USB commands, no secrets printed. |
| ESP32 NVS storage | Namespace `smarthatch` keys include `wifi_ssid`, `wifi_pass`, `device_id`, `device_key`, `base_url`, `anon_key`, `batch_id`, `provisioned`, `settings_json`, `boot_count` (source). | `SOURCE_ONLY_UNVERIFIED` | G5/section 7: confirm set/missing state only; never display/record secret values; verify factory/reset behavior under approval. |
| Uno EEPROM storage | Candidate stores egg selection/Day-1 journal (magic `0xE6`, address 0) and last turned slot (address 16); legacy uses different layouts; no external storage/SD card verified. | `SOURCE_ONLY_UNVERIFIED` | Host tests for corruption/recovery; physical fault-injection behavior in checklist H3/H8 under approved setup; do not assume persistence works until observed. |
| Uno USB serial | 9600 baud source/README diagnostic interface; v20 prints human-readable `Temperature:`/`Humidity:` text; advanced candidate uses ESP32 UART protocol lines. | `SOURCE_ONLY_UNVERIFIED` | Checklist A7, D3, G3: capture actual serial output and banner for the flashed image; treat USB as dev/bench diagnostic, not the production Flutter control path. |
| ESP32 Wi-Fi / Supabase path | v2 source implements portal provisioning, TLS ingest/settings poll, SNTP; actual hosted TEST deployment state and flashed image are unverified and conflict across READMEs. | `SOURCE_ONLY_UNVERIFIED` / `UNKNOWN` (deployed state) | Checklist G1, G5–G7: identify flashed image, verify provisioning/status without secrets, correlate TEST ingest under authorized procedure, test network loss; do not access production MAIN. |
| External storage | No SD card or other removable storage is verified in the candidate design. | `UNKNOWN` | Checklist B1/section 9: confirm whether any storage module is physically present and connected. |

## 7. Verification requirements and blockers

1. **Evidence rule:** Each physical fact requires a dated photo, nameplate photo, serial/boot log, measurement with instrument ID, or signed note. Until then it stays `OWNER_REPORTED`, `SOURCE_ONLY_UNVERIFIED`, or `UNKNOWN`; never `VERIFIED`.
2. **Order:** The physical checklist must be executed in order: section 1 pre-work safety gate (A1–A9) → section 2 unpowered inspection (B1–B9) → section 3 power-up with heater disconnected/dummy loads (C1–C6) → sections 4–8 (D1–D4, E1–E6, F1–F4, G1–G7, H1–H9) → section 9 sign-off (I1–I5). Unresolved stop conditions block downstream powered tests.
3. **Stop conditions:** Stop and de-energize on smoke, odor, discoloration, abnormal heat, relay chatter, unexpected actuator movement, reset/brownout, exposed conductor, or water leak; record and do not resume without qualified review.
4. **Heater rule:** Real heater operation is prohibited without (a) verified independent over-temperature cutoff, (b) qualified electrical/safety approval, (c) passed checklist evidence, and (d) recorded approval by Mary Charlyn Aguirre.
5. **Current blockers (all open):** flashed Uno/ESP32 identity; DHT11 vs DHT22; D5/D8/D9/D11 load ownership and whether populated; relay/buzzer polarity and boot/unpowered behavior; 12 V 2 A vs 25 W bulb power budget; relay contact ratings, fusing, isolation, separate 5 V supply/common ground; servo limits/supply/feedback; LCD address/size; DS1307 presence/battery/pull-ups; UART divider/levels and `lines=0`; v2 provisioning/NVS/hosted-state claims; brooder hardware mapping and dedicated fan driver/ratings/airflow; independent over-temperature cutoff; watchdog absence; documentation/datasheets/sign-offs.
6. **No implementation dependency is closed by this map:** It records what is known, reported, source-only, and unknown so firmware/contract work can proceed against explicit TBDs without inventing pins, ratings, polarity, or thresholds.

### 7.1 Checklist section status (all NOT STARTED)

| Checklist section | Scope | Current status | Blocks |
| --- | --- | --- | --- |
| 1. A1–A9 | Pre-work safety gate, qualified review, power budget, cutoff, firmware identity, conflict freeze, stop conditions | NOT STARTED | All powered work and real-load testing |
| 2. B1–B9 | Unpowered inspection, isolation/mains, relay ratings/polarity, pin/load trace, DHT, servo, UART/RTC, continuity, humidifier dry check | NOT STARTED | Any power-up claim |
| 3. C1–C6 | Power-up with heater disconnected/dummy loads, rails, boot/reset state, v20 humidifier check, repeated reset/switching | NOT STARTED | Operational firmware acceptance |
| 4. D1–D4 | Live sensor response, calibrated reference, update/display, humidity response | NOT STARTED | Sensor validity/calibration acceptance |
| 5. E1–E6 | Channel mapping/polarity, bulb dummy test, fan, humidifiers, buzzer, relay off-state/thermal | NOT STARTED | Actuator mapping and safe-state claims |
| 6. F1–F4 | Servo supply, boot homing, park vs turning, position feedback/end stops | NOT STARTED | Turning feature acceptance |
| 7. G1–G7 | Flashed identity, RTC, UART link/levels, bench fallback, provisioning, ingest correlation, network loss | NOT STARTED | Bridge/cloud integration claims |
| 8. H1–H9 | DHT fault, invalid reading, reset/power loss, independent cutoff, watchdog, UART loss, cloud fail-closed, recovery, brooder activation | NOT STARTED | Safety acceptance and heater-connected operation |
| 9. I1–I5 | Complete evidence, conflict disposition, tester sign-off, independent approvals (incl. Mary Charlyn Aguirre), final disposition | NOT STARTED | Any overall PASS disposition |

### 7.2 Required record fields for every verification item

- Checklist item ID and date/time; tester name/role; location.
- Physical board/module identifiers; firmware source path, commit, image hash; boot banner.
- Instrument IDs and calibration/check date; supply/load nameplates and settings.
- Expected result, observed result (`PASS` / `FAIL` / `NOT VERIFIED` / `NOT INSTALLED` / `N/A`), actual measured value/notes, and evidence reference (photo/log/measurement).
- Safety approval fields where applicable: qualified electrical/safety person, engineering owner, and physical safety approval authority (Mary Charlyn Aguirre) with approval status/date/evidence reference.

### 7.3 Source references consulted (source-only unless checklist evidence exists)

- `docs/firmware/README.md` — bench wiring/protocol notes (source-only; includes bench override warnings).
- `docs/firmware/arduino-smarthatch/src/main.cpp` — candidate Uno baseline pins/roles and unsafe overrides to remove.
- `docs/firmware/arduino-v20-stable/src/main.cpp` — historical Uno pin/roles and boot/fault hazards.
- `docs/firmware/esp32-smarthatch-v2/src/config.h` and `README.md` — candidate ESP32 pins, provisioning/NVS, timing, and flash-status conflict.
- `docs/firmware/esp32-smarthatch/esp32-smarthatch.ino` — historical bridge sketch.
- `arduino/SmartHatch_Uno/SmartHatch_Uno.ino` and `arduino/SmartHatch_Combined/SmartHatch_Combined.ino` — historical legacy brooder/incubator pin mappings and protocols.
- `docs/phase-1/PHYSICAL_AND_HARDWARE_CHECKLIST.md` — verification procedure, stop conditions, and sign-off fields.

**Final status statement:** No hardware item in this map is recorded as `VERIFIED`; owner-reported items (Uno/ESP32/hardware existence, brooder chamber, dedicated brooder fan) remain `OWNER_REPORTED`, source-level roles remain `SOURCE_ONLY_UNVERIFIED`, and unresolved physical facts remain `UNKNOWN`. Physical verification status is **NOT STARTED**, and real heater/egg operation is prohibited.
