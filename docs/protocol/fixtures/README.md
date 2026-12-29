# SmartHatch Protocol v1 Fixtures

- **Contract:** `docs/protocol/PROTOCOL_V1.md` (protocol `smarthatch`, version `1`)
- **Fixture set revision:** `1` (see `manifest.json`)
- **Status:** Phase 2 golden fixtures for review; no implementation, hardware, DB, network, or deployment involved
- **Manifest:** `manifest.json` is the machine-readable index (line counts, case IDs, expected classifications, requirement map)

## 1. Purpose and organization

These fixtures are executable test vectors for the shared semantic contract. Every test suite (Dart/Flutter parser, ESP32 bridge, Uno parser/fixtures, backend test harness) MUST consume the same files rather than inventing parallel interpretations. They contain **application/operator JSON Lines messages**; the UART frame cases are raw frame/error vectors in `invalid_messages.ndjson`.

| File | Format | Lines | Purpose |
| --- | --- | --- | --- |
| `valid_commands.ndjson` | Protocol messages | 8 | One valid example per command (`SET_ACTUATOR`, `START_BROODER`, `STOP_BROODER`, `SET_INCUBATOR_CONFIGURATION`, `SET_BROODER_CONFIGURATION`, `REQUEST_STATUS`), an idempotent retry duplicate, and a schema-valid capability-gated `brooder_fan` command |
| `valid_command_results.ndjson` | Protocol messages | 14 | Receipt + application results; every outcome (`applied`, `rejected`, `invalid`, `expired`, `busy`, `outcome_unknown`); config readback; `replayed:true`; `replayed:false` |
| `valid_telemetry.ndjson` | Protocol messages | 2 | Telemetry with explicit unknown actuator/turning/brooder states, all four sensor statuses, missing config, and a cold-boot snapshot with unknown clock/timestamp null |
| `valid_status.ndjson` | Protocol messages | 3 | Correlated ready status, fault status (latched blocking sensor fault), degraded status (warning actuator fault, synthetic confirmed `brooder_fan` capability) |
| `valid_protocol_errors.ndjson` | Protocol messages | 2 | Valid `protocol_error` replies for unsupported `protocol_version` and a legacy dialect rejection |
| `invalid_messages.ndjson` | Wrapper case records | 23 | Inputs that MUST be rejected with the expected error code: unsupported/missing/wrong-type version, five legacy dialects, malformed/truncated, oversize metadata (application + UART), UART CRC/version/escape errors, empty telemetry, false-ready snapshot, brooder-fan-without-mapping snapshot, unknown command, force-ON field, `state:"unknown"`, missing explicit activation, forbidden `failed` outcome |
| `manifest.json` | Index | — | File/line inventory, scenario notes, expected valid/invalid classification, coverage, requirement map |

All valid files contain **wire-ready protocol messages only** (no metadata fields); unknown fields are invalid. All invalid-file lines are **wrapper records** so the fixture file itself remains valid NDJSON even when the embedded input is not valid JSON.

## 2. Invalid-file wrapper record schema

Each line of `invalid_messages.ndjson` is a valid JSON object:

| Field | Rule |
| --- | --- |
| `case_id` | Unique case identifier (`inv-...`) |
| `requirements` | Array of requirement IDs from `PROTOCOL_V1.md` section 11 |
| `classification` | Always `"invalid"` (must not be accepted/applied) |
| `transport` | `application_jsonl`, `application_jsonl_metadata`, `uart_frame`, or `uart_frame_metadata` |
| `input_kind` | `wire_message` (input is an object to serialize as one compact JSON line + LF), `raw_line` (input is a literal string of bytes/lines to feed), `oversize_metadata` (input is `null`; synthesize per `oversize`) |
| `input` | Object for `wire_message`, string for `raw_line`, `null` for `oversize_metadata` |
| `oversize` | Present only for `oversize_metadata`: `max_message_bytes`/`max_frame_bytes`, `generated_byte_length`, `synthetic_rule` |
| `expected` | `{ "accepted": false, "error_code": "<registry code>", "reply_message_type": "protocol_error"\|"uart_error_frame"\|null, "note"?: "..." }` |

Tests MUST feed `wire_message` inputs as serialized JSON (not by bypassing JSON parsing with the already-parsed object) and MUST feed `raw_line` inputs verbatim as bytes/characters. For `oversize_metadata`, synthesize a line exactly as described by `synthetic_rule`, then confirm rejection and that the receiver resynchronizes to the next valid line.

## 3. Expected classification and semantics

- **Valid files:** every line MUST parse and validate against `PROTOCOL_V1.md` with zero schema errors and zero unknown fields. Runtime outcome may depend on scenario state/capability as documented per line in `manifest.json` (for example `valid_commands.ndjson#L8` is schema-valid but expected `rejected`/`capability_not_declared` when `brooder_fan` is not declared+confirmed).
- **Invalid file:** every line MUST be rejected (`accepted == false`) with exactly the `expected.error_code`; for wire messages no state may change, and where a reply is applicable it MUST be a `protocol_error` (or UART `E` frame) carrying the registry code. Receivers MUST NOT echo raw untrusted content or enter an error loop.
- **Protocol error replies:** `valid_protocol_errors.ndjson#L1` answers `invalid_messages.ndjson#L1`; `valid_protocol_errors.ndjson#L2` answers legacy input `invalid_messages.ndjson#L4`.
- **Scenario wiring:** `valid_commands.ndjson#L6` (`REQUEST_STATUS`) corresponds to `valid_status.ndjson#L1` (sequence `107`, `request_command_id: cmd-request-status-001`) and `valid_command_results.ndjson#L7` (`result_data.status_sequence: 107`). The duplicate retry is `valid_commands.ndjson#L7` (same IDs/content as L1, new sequence `16`), answered by `valid_command_results.ndjson#L14` (`replayed: true`); conflicting reuse is `valid_command_results.ndjson#L10` (`invalid`/`idempotency_conflict`).
- **Outcome expectations:** `receipt` results have `outcome: null` and MUST NOT be treated as applied/validated/running. `applied` means controller-reported logical state only; `physical_verified` is `false` everywhere and no fixture proves physical actuation. Client timeout maps to `outcome_unknown`, never `failed` (rejected `failed` outcome vector: `invalid_messages.ndjson#L23`). An identical duplicate retry with a cached terminal result (`valid_commands.ndjson#L7` → `valid_command_results.ndjson#L14`) replays `replayed:true` without re-execution even after `expires_at`; an expired command with no cached result is rejected `expired`.
- **Unknown-state expectations:** absent/unknown actuators, turning, and brooder state in `valid_telemetry.ndjson` MUST map to `unknown`, never `off`/`inactive`/`stopped`. A complete snapshot with all-missing sensors MUST be `not_ready`; an empty frame MUST be rejected (`invalid_messages.ndjson#L16`); a snapshot claiming `ready` with missing sensors/unloaded config MUST be rejected (`#L17`).
- **Capability gating:** `brooder_fan` is allowed only with `brooder_fan.capability_declared == true` AND `physical_mapping_confirmed == true` (`valid_status.ndjson#L3` is a synthetic confirmed scenario); a snapshot claiming it otherwise is invalid (`invalid_messages.ndjson#L18`); a command targeting it on an undeclared device is rejected (`valid_commands.ndjson#L8` / `valid_command_results.ndjson#L8`). No fixture assigns pins, relays, or thresholds.
- **Legacy rejection:** all legacy Flutter, Combined, v2-UART, and plain-text inputs in `invalid_messages.ndjson#L4`–`#L8` MUST be rejected explicitly; no parser may fall back or double-parse.

## 4. Requirement mapping summary

`manifest.json` maps each requirement to fixture references (`file#Lline`):

| Requirement (PROTOCOL_V1.md §11) | Primary fixture evidence |
| --- | --- |
| R-01 versioning | `valid_commands.ndjson#L1`; `invalid_messages.ndjson#L1–L3`; `valid_protocol_errors.ndjson#L1` |
| R-02 framing/CRC/limits | `invalid_messages.ndjson#L11–L15` |
| R-03 legacy rejection | `invalid_messages.ndjson#L4–L8`; `valid_protocol_errors.ndjson#L2` |
| R-04 local authority / cloud excluded | `manifest.json#notes` (contract rule; not representable in a single message fixture) |
| R-05 command schemas | `valid_commands.ndjson#L1–L6`; `invalid_messages.ndjson#L19` |
| R-06 authority rules | `valid_commands.ndjson#L1–L6`; `valid_command_results.ndjson#L9` |
| R-07 no force-ON / actuator safety | `valid_commands.ndjson#L1,L8`; `valid_command_results.ndjson#L8`; `invalid_messages.ndjson#L20,L21` |
| R-08 brooder lifecycle | `valid_commands.ndjson#L2,L3`; `valid_command_results.ndjson#L3,L4`; `invalid_messages.ndjson#L22` |
| R-09 config atomic/versioned/readback | `valid_commands.ndjson#L4,L5`; `valid_command_results.ndjson#L5,L6` |
| R-10 correlated status | `valid_commands.ndjson#L6`; `valid_status.ndjson#L1`; `valid_command_results.ndjson#L7` |
| R-11 ACK stages not physical | `valid_command_results.ndjson#L1–L3`; `valid_status.ndjson#L1` |
| R-12 outcome semantics/timeout | `valid_command_results.ndjson#L10–L13`; `invalid_messages.ndjson#L23` |
| R-13 retry/idempotency | `valid_commands.ndjson#L7`; `valid_command_results.ndjson#L10,L14` |
| R-14 snapshot fields | `valid_telemetry.ndjson#L1,L2`; `valid_status.ndjson#L1–L3` |
| R-15 unknown/readiness states | `valid_telemetry.ndjson#L1,L2`; `valid_status.ndjson#L2,L3` |
| R-16 empty telemetry never ready | `valid_telemetry.ndjson#L1,L2`; `valid_status.ndjson#L1`; `invalid_messages.ndjson#L16,L17` |
| R-17 brooder_fan capability gate | `valid_status.ndjson#L3`; `valid_commands.ndjson#L8`; `valid_command_results.ndjson#L8`; `invalid_messages.ndjson#L18` |
| R-18 explicit rejection/error handling | `invalid_messages.ndjson#L1–L23` |

## 5. How tests should use the fixtures

1. **Load manifest:** read `manifest.json`; assert file line counts match actual non-empty lines and every `manifest.coverage` reference resolves.
2. **Valid pass (applications/parsers):** parse every valid file line as UTF-8 JSON, validate strict envelope/message schema, unknown-field rejection, enums, field invariants, and manifest-expected classification. Fail the test on any coercion, defaulting missing state to `false`/`off`/`stopped`, or acceptance of `protocol_version != 1`.
3. **Invalid pass:** for each wrapper, feed input per `input_kind` to the parser under test and assert rejection with the exact `expected.error_code`, zero state mutation, and applicable `protocol_error`/UART error reply shape. For raw application strings, feed the string plus LF; do not pre-parse.
4. **State/UI interpretation tests:** feed `valid_command_results.ndjson` and `valid_telemetry/status` into controller/UI reducers and assert: receipt ≠ applied; `applied` shows commanded/reported only with `physical_verified:false`; timeout/`outcome_unknown` is not "failed"; unknown states are distinct from off/inactive/stopped; brooder activation requires explicit `START_BROODER` (no auto-start from boot/completion); readiness is per chamber and MVP-empty frames cannot produce `ready`.
5. **Cross-language parity:** run the same fixtures against Dart, ESP32 bridge/native, and Uno host parsers once implemented; record per-case pass/fail in the integration report. The UART frame vectors in `invalid_messages.ndjson` are host-level framing tests only; they do not authorize hardware access.
6. **No hardware implications:** passing fixtures never counts as physical verification, never energizes hardware, and never substitutes for the physical checklist or Mary Charlyn Aguirre's approval.

## 6. Versioning and change control

- Fixture set version is `{protocol_version: 1, fixture_set_revision: 1}` recorded in `manifest.json` and this README. `protocol_version` tracks the wire contract; `fixture_set_revision` increments for additive fixture corrections that do not change v1 semantics.
- After contract approval, existing valid/invalid classifications and wire shapes are frozen. Any semantic change requires a new `protocol_version` (and new fixture files/revision) rather than silently editing v1 vectors. Adding a case increments `fixture_set_revision` and updates `manifest.json` line references and README counts in the same change.
- Legacy dialects are permanently rejected in v1; do not add v1 fixtures that expect legacy inputs to be accepted.
- New fixtures MUST be valid JSON/NDJSON, map to requirement IDs, declare expected classification/outcome, and avoid invented pins, thresholds, or physical-verification claims.
