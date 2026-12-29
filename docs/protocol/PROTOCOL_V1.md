# SmartHatch Protocol v1 — Normative Contract

- **Status:** Phase 2 draft contract for review (no implementation, hardware, DB, or deployment performed)
- **Protocol name:** `smarthatch` · **Protocol version:** `1` (integer) · **Fixture manifest:** `docs/protocol/fixtures/manifest.json`
- **Applies to:** local authority on Uno, ESP32 bridge, Flutter/local operator application boundary
- **Companions:** `docs/phase-1/GPT_RESPONSE_2026-12-29.md`, `GPT_RESPONSE_2026-12-29_FOLLOWUP.md`, `OWNER_DECISIONS_2026-12-29.md`, `RBAC_REFERENCE_2026-12-29.md`
- **Key words:** MUST, MUST NOT, SHOULD, MAY are normative. Anything marked **PROPOSED** is a binding sketch that MUST be frozen with firmware review before implementation.

## 1. Scope and non-goals

This contract defines two bindings of one semantic model:

1. **Application/operator boundary:** versioned JSON Lines (UTF-8) messages between a local operator interface (local console, approved local gateway, or test fixture) and the controller pair.
2. **ESP32–Uno UART binding:** a separate compact, framed, versioned wire format carrying the same semantics. JSON is not forced onto the Uno.

**In scope:** six commands (`SET_ACTUATOR`, `START_BROODER`, `STOP_BROODER`, `SET_INCUBATOR_CONFIGURATION`, `SET_BROODER_CONFIGURATION`, `REQUEST_STATUS`), results/ACK stages, outcomes, telemetry/status snapshots, readiness, unknown states, capability gating, idempotency, compatibility rejection, and fixtures.

**Non-goals for this increment:** no cloud actuator command queue, no command dispatch through Supabase or the internet, no physical pin/relay/threshold invention, no physical verification claim, no firmware or app implementation, no prototype DB changes. Brooder chamber and dedicated brooder fan are owner-reported; the protocol supports them only through device-declared capabilities and confirmed physical mapping.

## 2. Versioning, authority, and security assumptions

- `protocol` MUST equal `"smarthatch"`. `protocol_version` MUST be integer `1`. A receiver MUST explicitly reject any other integer version (`unsupported_protocol_version`), and any missing/non-integer version (`missing_field`/`invalid_field_type`); it MUST NOT try another dialect.
- Real-time control and safety authority stay on the **Uno**. The ESP32 is a bridge (telemetry, time/config relay, transport translation) and MUST NOT originate actuator or lifecycle decisions. The Uno MUST keep controlling safely if Wi-Fi, Supabase, ESP32, or the operator link is lost.
- **Cloud exclusion:** in this increment no cloud path may transport, enqueue, or dispatch `command` frames. Supabase holds desired configuration, audit, and telemetry only. Any cloud-received command envelope is out of scope and MUST be rejected; no device polls the cloud for commands.
- Commands are accepted only on a trusted **local** channel (local operator interface or ESP32-Uno UART from a locally authorized operator session). `authority_context` is a claim inside that local trust boundary; the local channel/bridge MUST authenticate the actor before forwarding. Device identity (`device_id`) and session/batch (`batch_id`) are identities, never secrets.
- Authority is role-scoped: `local_operator` (local manual actuator requests + read), `farm_owner` (brooder lifecycle, incubator/brooder configuration, read), `read_only` (read/status only). Per owner decision, only the per-batch farm owner may change configuration or start/stop brooder lifecycle. No `operations`/admin override is defined in v1.
- Sequence numbers, IDs, and ACKs are not physical proof. No field in v1 proves an actuator physically moved; `physical_verified` MUST be `false`.
- Unsupported versions and legacy frames MUST be rejected explicitly; never silently reinterpret old text/JSON (section 4.3).

## 3. Transport bindings and framing

### 3.1 Application/operator boundary — JSON Lines

- One compact JSON object per line, UTF-8, terminated by LF (`\n`). Receivers MAY accept CRLF and MUST ignore empty lines. Emitters MUST emit LF, no BOM, no comments, no trailing whitespace requirements.
- Maximum message size: **4096 bytes** including LF. Larger input is `message_oversize` (discard; rate-limited `protocol_error` only when a safe reply is possible).
- Strict JSON: arrays/scalars as top-level frames are invalid; duplicate keys, `NaN`, `Infinity`, comments, and numeric/string/bool coercions are invalid. Unknown fields at envelope, message, or payload level are invalid (`unknown_field`). Missing required fields are invalid (`missing_field`).
- Malformed or truncated JSON is `malformed_message`. On invalid input, a receiver MAY emit one rate-limited `protocol_error` (never echoing raw untrusted content); no `command_result` may be fabricated for a command that did not validate as a command frame.
- The same logical message schema is used by fixtures. A `command` frame is valid at this boundary only on the local trusted channel defined in section 2.

### 3.2 ESP32–Uno UART binding — **PROPOSED** frame grammar (`uart-frame-v1`)

Physical link: 9600 8N1, full-duplex ASCII, bounded non-blocking reads. `uart-frame-v1` is **PROPOSED** and not implemented/verified. It carries the same semantics as section 5–9, compactly.

- Frame: `@SH<ver><type>,<seq>,<len>,<payload>,<crc>\n` (LF terminates; a CR before LF is ignored on receive).
- `<ver>`: one ASCII digit, `1` only. `<type>`: one char — `H` hello/identity+versions, `C` command, `R` command_result, `T` telemetry, `S` status, `E` protocol_error.
- `<seq>`: decimal `1..65535`, per sender/direction per boot, monotonic, wraps `65535→1` (never `0`). It is the sender's sequence for that binding and maps to the semantic envelope `sequence` (per-boot controller stream for device-originated messages; operator stream for commands). A valid `H` frame re-baselines the peer's `boot_id`, versions, and sequence expectation after reset.
- `<len>`: decimal `1..128`, byte length of the **escaped** `<payload>`. Maximum total frame length is **192 bytes** including LF; longer lines are oversize and discarded through the next LF (`frame_too_long`).
- `<payload>`: percent-escaped ASCII stream of `;`-separated `key=value` tokens using the semantic JSON field names; nested fields use dotted keys (e.g. `actuators.incubator_fan.reported_state=off`), arrays use `name.N`. Structural delimiters `,`, `;`, `=` remain literal; within a key or value, the bytes `%`, `,`, `;`, `=` and any byte outside `0x20..0x7E` are encoded `%XX` (uppercase on encode; decode accepts upper/lower). An invalid `%` escape, bad `<len>`, or malformed token is `frame_escape_invalid`/`frame_payload_invalid`. Exact per-type token registry is **TBD-UART-TOKENS** (open item).
- `<crc>`: 4 uppercase hex digits of CRC-16/CCITT-FALSE (poly `0x1021`, init `0xFFFF`, no reflection, no final XOR) over bytes from `@SH` through the last byte of `<payload>` (the comma before `<crc>` is excluded). CRC mismatch → discard (`frame_crc_error`).
- **Error handling:** detect start magic `@SH`; any byte before it is discarded as noise (legacy lines starting `{`, `RTC,`, `CFG,`, `ACK,`, `ERR,`, `EVT,`, `TURN,`, `Temperature:` are `legacy_frame_rejected`, never parsed as v1). Oversize, bad CRC/escape, unsupported version (`unsupported_uart_version`), or unknown type are discarded; emitter MAY send a rate-limited `E` frame (max 1 per second per error code) with payload `code=<CODE>;ref_seq=<received seq or 0>`, and MUST NOT reply to an `E` frame (no error loops). No partial application on any frame error.
- Payloads are limited to fields required by this contract; a binding encoder MUST NOT emit fields for unconfirmed capabilities/pins.

### 3.3 Rejection of legacy dialects

The receiver MUST reject the following explicitly and MUST NOT map them to v1 semantics:

| Legacy input | Example shape | v1 rejection |
| --- | --- | --- |
| Flutter legacy newline JSON | `{"type":"command","id":"c1","actuator":"incubatorBulb","state":true}`; `{"type":"telemetry",...}`; `{"type":"ack",...}`; `lcdUpdate` | `legacy_dialect_rejected` (on UART `legacy_frame_rejected`) |
| ESP32 v2 legacy UART | `{"t1":36.8,"h1":55.2}`, `RTC,...`, `EGG,...`, `CFG,...,<crc>`, `ACK,CFG,<seq>`, `ERR,CFG,<seq>,<code>`, `EVT,COMPLETE,...`, `TURN,...` | `legacy_dialect_rejected` / `legacy_frame_rejected` |
| SmartHatch_Combined numeric JSON | `{"id":101,"cmd":"STATUS"}` | `legacy_dialect_rejected` |
| SmartHatch_Uno / v20 USB text | `BROODER_START`, `Temperature: 37.4`, `Humidity: 55.0` | `malformed_message` / `legacy_frame_rejected` |

## 4. Common envelope

All application messages are strict objects. Required keys (null allowed only where stated):

| Field | Rule |
| --- | --- |
| `protocol` | string, exactly `"smarthatch"` |
| `protocol_version` | integer, exactly `1` |
| `message_type` | `command` \| `command_result` \| `telemetry` \| `status` \| `protocol_error` |
| `device_id` | string, `^[A-Za-z0-9][A-Za-z0-9._:-]{0,63}$` (target on commands, source on device messages) |
| `batch_id` | same ID pattern or `null` (null = no bound batch; JSON key required) |
| `boot_id` | string `^[A-Za-z0-9_-]{1,32}$` or `null` (controller boot epoch; required non-null on device-originated messages; `null` on commands) |
| `sequence` | integer `0..9007199254740991`; sender stream: operator commands vs controller-originated messages (increments by 1 per emitted message across `command_result`/`telemetry`/`status`/`protocol_error` within `boot_id`). A replayed cached result is a new outbound message with a new controller `sequence` and `replayed:true` |

Device-originated messages (`command_result`, `telemetry`, `status`, `protocol_error`) additionally require:

| Field | Rule |
| --- | --- |
| `timestamp` | RFC 3339 UTC ending `Z` (`YYYY-MM-DDTHH:MM:SS[.sss]Z`) or `null`; MUST be non-null iff `clock_status == "synced"` |
| `time_source` | `sntp` \| `rtc` \| `bridge` \| `unknown`; `clock_status == "unknown"` ⇒ `unknown`; synced ⇒ not `unknown` |
| `clock_status` | `synced` \| `unsynced` \| `unknown` |

IDs: ASCII pattern `^[A-Za-z0-9][A-Za-z0-9._:-]{0,63}$` (UUIDs fit). No ID is a credential. Batch/session identity MUST match the controller's bound batch for state-changing commands; mismatch or missing bound batch rejects (`batch_mismatch`/`no_bound_batch`).

## 5. Commands

Command-only required fields (in addition to common envelope; unknown fields forbidden):

| Field | Rule |
| --- | --- |
| `command_id` | ID string, unique per logical command; retries reuse it |
| `idempotency_key` | ID string; retries reuse it identically |
| `issued_at`, `expires_at` | RFC 3339 UTC `Z`; `expires_at > issued_at`; TTL/max lifetime **TBD-TTL** (controller-configured) |
| `authority_context` | `local_operator` \| `farm_owner` \| `read_only` |
| `command` | one of the six names below |
| `payload` | strict object per command (below) |

`boot_id` MUST be `null` on commands (`sequence` is the operator stream). Controller checks expiry against a trusted clock; untrusted clock rejects state-changing commands (`clock_untrusted`).

| Command | Allowed `authority_context` | Payload fields | Core validation / effect |
| --- | --- | --- | --- |
| `SET_ACTUATOR` | `local_operator` only | `actuator` (canonical ID), `state` (`on`\|`off`) | Manual request only; actuator must be supported and manually controllable; rounded through safety/readiness policy; never force-ON |
| `START_BROODER` | `farm_owner` only | `explicit_activation` (boolean, MUST be `true`) | Explicit operator lifecycle start; no auto-start from boot/day/hatch/completion/reset |
| `STOP_BROODER` | `farm_owner` only | `{}` (no fields) | Explicit lifecycle stop; idempotent if already stopped; not a system emergency stop |
| `SET_INCUBATOR_CONFIGURATION` | `farm_owner` only | `config_version` (int ≥1), `settings` (incubator object) | Validate whole config atomically, apply or reject nothing; readback version |
| `SET_BROODER_CONFIGURATION` | `farm_owner` only | `config_version` (int ≥1), `settings` (brooder object) | Same atomic/versioned/readback rules; brooder fan field is capability-gated |
| `REQUEST_STATUS` | `local_operator` \| `farm_owner` \| `read_only` | `{}` (no fields) | Read-only; `batch_id` may be `null` or match bound batch; returns correlated status |

### 5.1 Canonical actuator IDs and manual policy

`incubator_heater`, `incubator_fan`, `incubator_exhaust_fan`, `incubator_humidifier`, `incubator_humidifier_secondary` (capability-gated), `brooder_heater`, `brooder_humidifier`, `brooder_fan` (capability + confirmed physical mapping only). `egg_turner` is not in `actuators`; turning is reported in the `turning` block, and `SET_ACTUATOR` for `egg_turner` rejects `not_manually_controllable`.

`SET_ACTUATOR` validation order: schema → authority (`local_operator`, else `authorization_denied`) → batch/session → capability (unsupported → `capability_not_declared`; `brooder_fan` without confirmed mapping → `physical_mapping_unconfirmed`) → safety/readiness for the affected chamber. A heater ON while unready, faulted, or fault-latched rejects `safety_blocked`/`not_ready`; commands never bypass safety interlocks or force an output ON. Accepted command returns `applied` with `commanded_state` and `reported_state` (logical firmware-reported state, not physical proof). `state` MUST be `on` or `off`, never `unknown`.

### 5.2 Brooder lifecycle

- Valid states: `stopped` (including boot/reset default), `running`, and `unknown` (state cannot be established). Boot/reset, day/hatch date, completion, or schedules MUST NOT start the brooder. Only accepted `START_BROODER` (`explicit_activation: true`, `farm_owner`) transitions `stopped → running`; `START_BROODER` while already `running` rejects `already_running` (a retry of the same command returns the cached result instead).
- `START_BROODER` requires declared brooder chamber capability, loaded+valid brooder configuration, required fresh brooder sensors, and no blocking brooder fault (`not_ready`, `config_missing`, `safety_blocked`, `interlock_blocked` otherwise). `STOP_BROODER` is never blocked by readiness/config/sensor faults (only authorization, batch, expiry, capability, transport); stopping a stopped brooder returns `applied` readback `stopped`. `STOP_BROODER` only stops the brooder; it is not an emergency stop for the incubator or whole system. Simultaneous incubator+brooder operation occurs only if local safety/power interlock policy permits; otherwise `interlock_blocked` or `busy`.
- Brooder fan: owner-reported existence is not mapping confirmation. `brooder_fan` may appear in `capabilities.actuators`, telemetry, and `SET_BROODER_CONFIGURATION` fan settings ONLY when `capabilities.brooder_fan.capability_declared == true` AND `physical_mapping_confirmed == true`. No pin/relay is defined by this protocol.

### 5.3 Configuration commands (atomic, versioned, readback)

- `settings` (incubator): `profile_code` (`^[A-Z0-9]{1,7}$`), `start_date` (`YYYY-MM-DD`), `incubation_days` (int ≥2), `lockdown_day` (int, `1..incubation_days-1`), `target_temperature_c` (finite number), `target_humidity_percent` (finite number 0–100), `turning_interval_hours` (int 1–24; 0/disabled turning is not defined in v1). Brooder `settings`: `target_temperature_c` (finite number), `target_humidity_percent` (finite number 0–100), optional `brooder_fan_enabled` (boolean; rejected `physical_mapping_unconfirmed`/`capability_not_declared` unless fan capability and physical mapping are confirmed). These structural bounds align with the current server envelope as a compatibility floor; operational safety envelopes and species limits remain controller policy and **TBD-LIMITS**.
- Physical safety envelopes, hysteresis, and operating limits are controller policy and **TBD-LIMITS** (approval-controlled by owner/Mary Charlyn Aguirre; no thresholds invented here). Values outside the controller's approved envelope reject `out_of_range`/`invalid_configuration`; structural violations reject `invalid_configuration`; the previous configuration stays active and no partial apply occurs.
- `config_version` is a client-assigned monotonic integer ≥1. Lower than active → rejected `stale_config_version`; equal with identical settings → idempotent `applied` readback; equal with different settings → rejected `config_version_conflict`; higher and valid → atomically apply, persist last-known-good, increment active version. Persistence failure rejects `persistence_failed` with old config preserved. Applied readback returns `requested_version`, `active_version`, and the normalized active settings. Missing/corrupt stored config never silently falls back to defaults; readiness reports `not_ready`/`fault` with `config_missing`/`config_invalid`.

### 5.4 `REQUEST_STATUS`

Read-only. Controller emits a `status` message (section 8) carrying `request_command_id` + `request_idempotency_key` (non-null when correlated), immediately followed by `command_result` (`applied`, `result_data.status_sequence` = the status message's `sequence`). It never changes actuators, config, lifecycle, or readiness. `batch_id: null` is allowed even when a batch is bound; a non-null mismatched `batch_id` rejects `batch_mismatch`.

### 5.5 Validation and processing order (normative)

1. Framing/parse: JSON object (or UART frame), size limit, CRC/escape; reject `malformed_message`/`message_oversize`/frame errors.
2. Version/schema: `protocol`/`protocol_version`/`message_type`, strict keys/types/enums; reject `unsupported_protocol_version`/missing/invalid/unknown fields.
3. Identity/authority: `device_id`, `batch_id`, `authority_context`; reject `batch_mismatch`/`no_bound_batch`/`authorization_denied`.
4. Clock/expiry: trusted controller clock and `expires_at`; reject `clock_untrusted`/`invalid_expiry`/`expired` (`command_expired`) for new execution. An identical duplicate retry with a still-cached terminal result is replayed in step 5 without re-execution even if expired.
5. Idempotency: check `(command_id, idempotency_key)` against retained results; identical content with a cached terminal result replays it with `replayed:true`; same pair with different content rejects `idempotency_conflict`.
6. Capability/lifecycle/safety: capability declaration (and confirmed mapping for `brooder_fan`), lifecycle state, readiness and interlocks; reject with the specific registry code.
7. Apply atomically and persist: config or lifecycle change and terminal result are committed together where durable state is required; persistence failure rejects without partial change.
8. Respond: optional `receipt` first, then exactly one terminal `application` result. A command is never considered applied before step 7 completes.

## 6. Command results, stages, outcomes, and errors

`command_result` fields: common envelope + device-origin fields, plus:

| Field | Rule |
| --- | --- |
| `command_id`, `idempotency_key`, `command` | echo the originating command |
| `stage` | `receipt` \| `application` |
| `outcome` | `null` when `stage == "receipt"`; otherwise one of `applied`, `rejected`, `invalid`, `expired`, `busy`, `outcome_unknown` |
| `error_code` | `null` when `outcome == "applied"` or receipt; otherwise a non-empty registry code |
| `replayed` | boolean; `true` marks a cached result re-emitted for a duplicate idempotent retry |
| `result_data` | `null` on receipt; required object for `applied`; object or `null` otherwise |

- **`stage: receipt`** = receipt ACK only: frame received/parsed/correlated. It MUST NOT be shown as validated, applied, or physically true; no state is promised; `outcome` and `error_code` are `null`. Controller MAY emit a receipt for any command (at most once per command_id/idempotency_key).
- **`stage: application`** = terminal result of validation/execution attempt. Exactly one terminal result exists per command (retries replay it). `applied` means the controller accepted and applied the logical state; it is **not** physical verification. `physical_verified` is always `false` in v1: there is no independent actuator feedback.
- **Outcome semantics:** `applied` = logical state applied (readback provided); `rejected` = valid request deliberately refused (authorization, safety, capability, batch, lifecycle, stale config, clock); `invalid` = failed protocol/validation checks (schema, unknown field/command, idempotency conflict, bad payload); `expired` = too old to execute (`command_expired`); `busy` = cannot safely process now (`controller_busy`); `outcome_unknown` = no conclusive result (e.g. reset/lost state mid-processing, result unavailable). **Client timeout** MUST be recorded/displayed as `outcome_unknown`, never `failed`/`rejected`; a retry reuses the same `command_id` and `idempotency_key` and original `issued_at`/`expires_at`.
- **UI state mapping:** commanded-unverified (sent, no terminal result) → reported-by-controller (`applied` + reported readback) → physically-verified (unavailable in v1, never displayed as verified); timeout → outcome unknown; explicit refusal → rejected.
- **`result_data` shapes for `applied` results:** `SET_ACTUATOR` → `{"actuator":{"id","commanded_state","reported_state","physical_verified":false}}`; `START_BROODER` → `{"brooder":{"state":"running","activation_source":"operator","activated_at":RFC3339|null}}`; `STOP_BROODER` → `{"brooder":{"state":"stopped","activation_source":null,"activated_at":null}}`; `SET_INCUBATOR_CONFIGURATION` → `{"configuration":{"chamber":"incubator","requested_version":N,"active_version":N,"settings":{...normalized readback...}}}`; `SET_BROODER_CONFIGURATION` → same with `"chamber":"brooder"`; `REQUEST_STATUS` → `{"status_sequence":N}` (sequence of the correlated `status` message). Non-applied results MAY return `result_data: null` or a current readback object.
- **Error code registry (closed for v1):** protocol — `unsupported_protocol_version`, `malformed_message`, `legacy_dialect_rejected`, `message_oversize`, `unknown_message_type`, `schema_invalid`, `missing_field`, `unknown_field`, `invalid_field_type`, `frame_crc_error`, `frame_escape_invalid`, `frame_payload_invalid`, `frame_too_long`, `legacy_frame_rejected`, `unsupported_uart_version`; command — `authorization_denied`, `batch_mismatch`, `no_bound_batch`, `unknown_command`, `invalid_payload`, `invalid_expiry`, `idempotency_conflict`, `command_expired`, `clock_untrusted`, `controller_busy`, `result_unavailable`, `reset_during_processing`, `not_ready`, `safety_blocked`, `fault_latched`, `interlock_blocked`, `capability_not_declared`, `physical_mapping_unconfirmed`, `not_manually_controllable`, `already_running`, `invalid_lifecycle_state`, `invalid_configuration`, `out_of_range`, `stale_config_version`, `config_version_conflict`, `config_missing`, `persistence_failed`.
- **`protocol_error` message:** common envelope + device-origin fields, plus `error_code` (registry string), `detail` (short safe string or `null`; MUST NOT echo raw untrusted input), `rejected_protocol_version` (sanitized string or `null`), `rejected_sequence` (integer or `null`), `rejected_message_type` (string or `null`). The responder's own `protocol_version` is always `1`. `protocol_error` never substitutes for a `command_result` on a command that validated and executed; invalid commands that fail before identity/correlation produce only a rate-limited error.

## 7. Idempotency, retries, expiry, and dedupe

- One logical command = one `(command_id, idempotency_key)` pair + immutable `command`, `payload`, `issued_at`, `expires_at`. A retry MUST reuse all of them identically; the transport envelope `sequence` and receipt time may differ. A new logical action (even identical payload) MUST use a new pair/key.
- Receiver dedupe window/retention is **configurable and TBD-DEDUPE** (time- and/or count-based). Within retention: duplicate pair + identical content → do not re-apply; re-emit the cached terminal `command_result` with `replayed: true` (or a receipt first). Same pair with different content → `invalid`/`idempotency_conflict`, never apply.
- Conversely, an already-cached terminal result for an identical duplicate retry is replayed with `replayed: true` without re-execution even after `expires_at`; it never executes again. If no cached result exists (retention expired/cache lost), expired commands are rejected `expired`/`command_expired` without applying. Untrusted clock rejects state-changing commands (`clock_untrusted`) unless a cached terminal result is being replayed. After dedupe retention expires, the fixed `expires_at` still prevents late execution.
- State-transition/config results intended for safe retry across reset MUST remain replayable for the retention window (durability mechanism **TBD-DEDUPE**); losing dedupe state MUST NOT authorize a fresh state change after expiry.
- Controller sequence (`sequence` on device messages) increments per emitted outbound message within `boot_id`; a replayed cached result is a new outbound message with a new controller `sequence` and `replayed: true`, preserving the original `command_id`/payload/outcome. New `boot_id` resets sequence. Client sequence (commands) increments per transmission within the sender session.

## 8. Telemetry and status snapshots

Both `telemetry` and `status` carry common envelope + device-origin fields plus the same snapshot body (strict; all keys required):

| Field | Rule |
| --- | --- |
| `firmware_versions` | `{"uno": <string 1..64>, "esp32": <string 1..64>}` required (never the sole readiness proof) |
| `capabilities` | `chambers` (array subset of `incubator`,`brooder`), `actuators` (array of canonical IDs, no duplicates), `brooder_fan` (`capability_declared`, `physical_mapping_confirmed` booleans). `brooder_fan` in `actuators` iff both booleans true; neither true without declaration |
| `sensors` | object with keys `incubator_temperature`, `incubator_humidity`, `brooder_temperature`, `brooder_humidity`; each `{value: finite number\|null, status: valid\|invalid\|stale\|missing, age_seconds: int 0..86400\|null, sampled_at: RFC3339\|null}`. `value` non-null iff `status=="valid"`; `missing` ⇒ value null & age null; `valid`/`stale` ⇒ age non-null; stale/invalid/missing never expose a live value |
| `actuators` | object map: every supported actuator ID → `{commanded_state: on\|off\|unknown, reported_state: on\|off\|unknown, physical_verified: false}`. Keys MUST match `capabilities.actuators`; missing/unsupported actuators are omitted, never defaulted OFF; `physical_verified: true` is invalid in v1 |
| `turning` | `{state: active\|inactive\|unknown, interval_minutes: int 0..1440\|null, turns_today: int\|null, last_turn_at: RFC3339\|null, last_turn_result: ok\|skipped\|failed\|unknown\|null}` |
| `brooder` | `{state: running\|stopped\|unknown, activation_source: "operator"\|null, activated_at: RFC3339\|null}`; `running` ⇒ `activation_source=="operator"`; stopped/unknown ⇒ null |
| `configuration` | `{incubator: {version: int≥1\|null, loaded: bool, valid: bool}, brooder: same}`; `loaded==false` ⇒ version null & valid false; `valid==true` ⇒ loaded true & version non-null |
| `faults` | array (possibly empty) of strict fault objects: `{code: registry code, chamber: incubator\|brooder\|system, severity: info\|warning\|blocking, latched: bool, since: RFC3339\|null}`. Fault code registry is in §8.1. Any blocking fault on a chamber requires that chamber's readiness to be `fault`; latched faults require recovery per safety requirements. |
| `readiness` | `{overall, incubator, brooder}`; chamber = `{state: ready\|not_ready\|degraded\|fault, reasons: [code,...]}`; reasons empty iff state `ready`, non-empty otherwise; `overall` aggregates declared chambers: fault > not_ready > degraded > ready |

`status` additionally carries `request_command_id` (ID string or `null`) and `request_idempotency_key` (ID string or `null`); both null for unsolicited status, both non-null and matching the `REQUEST_STATUS` command when correlated. `telemetry` MUST NOT carry these fields (strict schema).

### 8.1 Readiness and unknown-state rules

- Per-chamber readiness is evaluated independently (brooder status does not make the incubator unready unless a verified shared power/interlock constraint applies). `ready` requires ALL: compatible protocol + firmware versions (**TBD-VERSIONS** matrix), valid device identity and bound session/batch, required chamber sensors present with status `valid` and fresh age (threshold **TBD-LIMITS**), validated actuator configuration loaded (`loaded && valid`), no blocking fault for that chamber, and local safety initialization complete (boot-safe outputs, interlocks, config/EEPROM check).
- Unsupported/undeclared chambers report `not_ready` with reason `capability_not_declared` and are excluded from `overall`.
- An **empty or incomplete telemetry/status message is invalid** and MUST NOT mark any chamber ready. Missing sensor entries are invalid; explicit `status: "missing"` within a complete snapshot is valid data but prevents readiness (`ready` impossible with missing/stale/invalid required sensor).
- Unknown is explicit: `actuators.*.commanded_state`/`reported_state` and `turning.state`, `brooder.state` use `unknown` when not established; consumers MUST NOT map absent/unknown to `off`/`stopped`/`inactive`. Separate `commanded_state` (last accepted logical target), `reported_state` (controller-reported logical output), and `physical_verified` (always false, no independent feedback).
- Readiness reason codes: `versions_incompatible`, `identity_missing`, `session_unbound`, `capability_not_declared`, `sensor_missing`, `sensor_invalid`, `sensor_stale`, `sensor_freshness_unknown`, `config_missing`, `config_invalid`, `safety_init_incomplete`, `fault_active`, `physical_mapping_unconfirmed`, `shared_constraint`.
- Fault object: `{code, chamber: incubator\|brooder\|system, severity: info\|warning\|blocking, latched: bool, since: RFC3339\|null}`. Registry: `sensor_missing`, `sensor_invalid`, `sensor_stale`, `over_temperature`, `heater_sensor_fault`, `config_missing`, `config_invalid`, `persistence_failed`, `clock_untrusted`, `communication_loss`, `uart_crc_error`, `safety_init_incomplete`, `servo_fault`, `actuator_fault`, `capability_unconfirmed`, `interlock_blocked`. Any blocking fault on a chamber ⇒ that chamber `fault`; latched faults need recovery per safety requirements (not relaxed here).

## 9. Capabilities and physical verification boundary

- Capabilities come only from device reports. A command or status naming an undeclared actuator/chamber is rejected (`capability_not_declared`) or invalid snapshot. `brooder_fan` additionally requires `physical_mapping_confirmed == true` before appearing in `capabilities.actuators`, `actuators`, or fan settings; owner-reported existence alone is insufficient. No protocol field assigns pins, relays, polarity, or physical thresholds.
- Physical behavior (relay state, fan airflow, heater heat, servo motion) is verified only by the separate physical checklist with Mary Charlyn Aguirre's approval for heater-connected tests. No ACK, `applied` outcome, `reported_state`, or fixture pass counts as physical evidence.
- Emergency-stop/interlock behavior is local safety design; no emergency-stop command is added in v1. `STOP_BROODER` stops only the brooder.

## 10. Compatibility and migration

- v1 is strict. Version mismatch, legacy frame, malformed/truncated/oversize input, unknown fields, or unconfirmed capabilities are rejected with the codes above; never fall back to an older parser or reinterpret legacy payloads.
- Future incompatible semantics require `protocol_version` (and UART `<ver>`) increment; additive optional fields require an explicitly reviewed minor revision of this document and MUST NOT be silently accepted by v1 (strict unknown-field rejection remains). Stored fixtures are versioned with protocol version and fixture set revision.
- Implementation order per Phase 2: freeze this contract and fixtures first; firmware/Dart/bridge adapt against the same fixtures. No production DB, firmware flash, or live actuator operation in this increment.

## 11. Normative requirements

- **R-01** `protocol=="smarthatch"` and integer `protocol_version==1` on every application message; unsupported/missing versions rejected explicitly.
- **R-02** Strict JSON Lines framing at application boundary; strict compact framed UART at ESP32-Uno; bounded lengths, CRC, escaping, and error handling as section 3.
- **R-03** Legacy dialects rejected explicitly, never silently interpreted.
- **R-04** Cloud/network command dispatch excluded; local authority on Uno; ESP32 bridge cannot originate actuator/lifecycle decisions.
- **R-05** Commands carry `command_id`, `idempotency_key`, `issued_at`, `expires_at`, `authority_context`, `command`, `payload`; six command schemas exactly as section 5.
- **R-06** Per-command authorization: `SET_ACTUATOR` local operator only; lifecycle/config farm owner only; `REQUEST_STATUS` read-only.
- **R-07** `SET_ACTUATOR` never force-ON, never bypasses safety/readiness, rejects unsupported/unconfirmed actuators, never accepts `state:"unknown"`.
- **R-08** `START_BROODER` requires explicit activation, farm-owner authority, ready brooder, and never auto-starts from boot/day/hatch/completion/reset; `STOP_BROODER` only stops brooder and is idempotent.
- **R-09** Config commands are atomic, versioned, capability-gated, persisted, and return readback; invalid/stale/conflicting versions reject without partial apply.
- **R-10** `REQUEST_STATUS` is read-only and correlates status + command_result.
- **R-11** `command_result` separates `receipt` from `application`; `applied` never means physical verification; `physical_verified` is always false.
- **R-12** Outcomes are exactly `applied`/`rejected`/`invalid`/`expired`/`busy`/`outcome_unknown`; client timeout is `outcome_unknown`, never failed.
- **R-13** Retries reuse the same `command_id`/`idempotency_key` and immutable command fields; duplicates replay cached result with `replayed:true`; conflicts reject `idempotency_conflict`; dedupe window is configurable/TBD.
- **R-14** Telemetry/status include protocol/firmware versions, device/batch/boot identity, sequence, timestamp/time source/clock status, sensor value/status/age, commanded/reported actuator state, turning, brooder lifecycle, readiness/faults, config version.
- **R-15** Unknown states are explicit for actuators/turning/brooder; sensors distinguish valid/invalid/stale/missing; readiness values are ready/not_ready/degraded/fault per chamber.
- **R-16** Empty/incomplete telemetry is invalid and never ready; readiness requires compatible versions, identity/session, fresh valid required sensors, valid loaded config, no blocking fault, completed safety initialization.
- **R-17** `brooder_fan` appears only with declared capability AND confirmed physical mapping; no pins/relays/thresholds invented.
- **R-18** Unsupported versions, malformed/truncated/oversize inputs, unknown fields, and legacy frames rejected with registry codes; no error loops.

## 12. Open items / TBD

- **TBD-LIMITS:** approval-controlled safety envelopes, temperature/humidity/hysteresis bounds, sensor freshness/staleness thresholds, fault recovery/stability intervals (owner + Mary Charlyn Aguirre approval).
- **TBD-PINS:** verified actuator/brooder-fan pin-relay mapping, polarity, power budget, D5/D8/D9/D11 roles (physical checklist; inventory only).
- **TBD-DEDUPE:** dedupe retention window size and durable-across-reset mechanism.
- **TBD-TTL:** command default/max TTL and clock skew allowance.
- **TBD-UART-TOKENS:** freeze exact per-type UART payload token registry, size limit vs Uno RAM, hello/reset behavior, CRC vectors (PROPOSED grammar here).
- **TBD-VERSIONS:** compatibility matrix for protocol/firmware version readiness and flash identity.
- **TBD-AUTH:** concrete local/owner authentication channel and enforcement before `authority_context` is set; backend RPC reconciliation for farm-owner-only policy remains a separate deliverable.
- **TBD-SIMULTANEOUS:** incubator+brooder power/interlock policy and brooder fan operating mode/config fields.
- **TBD-TURN:** turning reporting/configuration boundaries; no manual turn command in v1.
- **TBD-TELEMETRY:** emission cadence, sequence wrap behavior, storage/retention in cloud.

## 13. Fixtures

Golden fixtures live in `docs/protocol/fixtures/` with usage rules in `fixtures/README.md` and machine-readable coverage in `fixtures/manifest.json`. Valid files contain wire-ready protocol messages; `invalid_messages.ndjson` contains test-case records wrapping invalid inputs (including raw-line and oversize metadata) with expected rejection codes.
