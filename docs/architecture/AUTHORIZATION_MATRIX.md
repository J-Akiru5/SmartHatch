# SmartHatch Authorization Matrix (v1 draft)

- **Status:** Phase 2 contract draft for review; not implemented, not deployed, and not a hosted-state verification.
- **Date:** 2026-12-29
- **Branch:** `phase-2/safety-contract-and-protocol-v1`
- **Scope:** Human, device, planned-admin, and maintenance authorization for incubator and brooder actions.
- **Companion contracts:** `CONTROL_AUTHORITY.md`, `CONFIGURATION_AUTHORITY.md`, `docs/phase-1/RBAC_REFERENCE_2026-12-29.md`, `docs/phase-1/OWNER_DECISIONS_2026-12-29.md`.
- **Governing owner policy (2026-12-29):** **Farm owner only** may change desired incubator/brooder settings and initiate/stop batch or brooder lifecycle. The per-batch `owner` role is the farm owner. There is no global admin role. Enforcement must be server-side (RLS/RPC), not hidden buttons.
- **Evidence basis:** Read-only review of snapshot `f59a9ac`; no hosted database, auth, deployment, or hardware was touched. TEST-only work applies; production MAIN remains out of bounds and untouched, and conflicting hosted deployment claims require separate verification.

## 1. Role definitions

| Role / identity | Definition | Authority scope | Notes / current state |
| --- | --- | --- | --- |
| **Farm owner** (per-batch `owner`) | Verified, non-anonymous account recorded in `incubation_ownership` for a batch; creator of the batch | Full authority over **their own** batch: view, record final result, approve/return monitor results, edit batch desired settings while Active, invite/revoke monitors, view access list/audit, request lifecycle actions | Confirmed by owner 2026-12-29 as "the owner" (farm owner, not platform owner). Does not gain authority over other owners' batches. In-app "admin" sign-in only exposes owner features for own batches. |
| **Monitor** | Verified account invited by the owner by email and accepted; `incubation_memberships` role `monitor` | Read-only view of batches explicitly shared with them; may submit a **provisional** hatch count while Active; sees "Waiting for owner confirmation" | Cannot approve/complete a batch, change settings, manage access, start batches, or control hardware. Up to 5 pending/active per batch; invitations expire after 7 days (per RBAC summary/source). |
| **Stranger / unverified / anonymous** | Any caller without a verified, non-anonymous email session and batch access | **No access at all** to private batches, settings, audit, or telemetry | Verified non-anonymous email required; server enforcement, not merely UI gating. |
| **Device identity** | Per-device credential (`X-Device-Key`) resolved to `trusted_devices`; not a user account | Authenticated device telemetry ingest (`sensor-ingest`, schema 2) and read-only settings poll (`device-settings`, api 2) only, within active enabled batch link | Credential stored hashed (`sha256`) server-side; no human role, no user/owner actions, no lifecycle or settings writes. Token rotation is out of scope for this increment. |
| **Planned admin scope — `catalog`** | Server-granted row in `incubation_admin_users` with scope `catalog`; explicitly **not live** | Intended narrow scope: edit species presets (incubator preset catalog) via `admin_upsert_incubator_preset` with mandatory reason/audit | Not live/deployed per RBAC summary and D44 headers. Does not grant batch operational authority. Preset write grants/RLS not open to clients. |
| **Planned admin scope — `operations`** | Server-granted row in `incubation_admin_users` with scope `operations`; explicitly **not live** | Planned as `catalog` plus batch-settings override in D44 source | **Conflicts** with owner-only operational policy because source `shared_save_batch_settings` accepts `incubation_is_admin('operations')`. Must not silently survive; requires owner-approved reconciliation (see §3 and §7). |
| **Demo-only admin screens** | `AdminPreviewScreen` / `lib/admin_preview.dart` fixture UI | None; fictional in-memory demo only | Never an authorization boundary; no login, database, hardware, or real permission changes. Not a global admin role. |
| **Local maintainer / technician** | Person with physical/USB/portal access to a device or bench | Device provisioning, diagnostics, recovery, and authorized local operator commands under the v1 contract | Separate audited technical pathway; does **not** grant farm operational authority or cloud bypass. Not an application role. |
| **Physical safety approver** | Mary Charlyn Aguirre (owner-designated, 2026-12-29) | Approves independent over-temperature protection and heater-connected physical verification | Not an app RBAC role; sign-off is pending and required before heater-connected operation. |

## 2. Action-by-role matrix

Legend: **Yes** = permitted (within own/shared scope); **No** = denied; **Provisional** = limited/provisional; **Not live** = planned only, no current server grant; **Conflict** = current source conflicts with owner policy and must be reconciled. Owner column means **own batch only** unless stated otherwise. All actions are additionally subject to server-side checks and state rules (e.g., Active status).

| Action | Farm owner (own batch) | Monitor (shared batch) | Stranger / unverified / anonymous | Device identity | Planned `catalog` scope (not live) | Planned `operations` scope (not live) | Enforcement / notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| View batch / monitoring | Yes | Yes (shared batches only) | No | No (ingest/poll only; no read of batch UI data beyond its own linked settings response) | No (no batch view implied) | No batch access implied; **Conflict** if treated as global viewer | RLS `incubation_can_read`, batch-scoped policies; monitor never sees owner's other batches. |
| Record final hatch result | Yes (final immediately) | No | No | No | No | No | Owner-only path; `shared_submit_result` / approval RPC; completed records frozen; cloud Completed is not physical Stop. |
| Submit provisional hatch count | No (owner records final) | Yes (while Active; provisional only) | No | No | No | No | Batch stays Active and shows "Waiting for owner confirmation" until owner approves. |
| Approve / disapprove / return result | Yes (sole authority) | No | No | No | No | No | `shared_review_result` checks `incubation_is_owner`; attributable audit. |
| Invite / revoke monitors | Yes (up to 5 pending/active; 7-day invite expiry) | No | No | No | No | No | `shared_invite_monitor`, `shared_revoke_monitor`; owner-only checks; audit. |
| View access list / audit trail | Yes (own batch access list and audit) | No | No | No | No | No (no audit-view grant defined) | Owner-select RLS on audit; access list owner projection; no user IDs/secrets leaked. |
| Edit desired incubator settings | Yes (own Active batch; reason required; server ranges) | No | No | No (validates/applies locally only) | No | **Conflict** — current D44 path allows `operations` override in `shared_save_batch_settings`; target **No** unless reconciled | Owner-only policy. Mandatory reason 10–500 chars in same audit row. Desired settings only; physical safety limits not overridable. |
| Edit desired brooder settings | Yes (own batch; once brooder settings contract/schema exists) | No | No | No (validates/applies locally only if/when defined) | No | No (no brooder schema/grant defined; conflict must not be extended) | Brooder backend schema does not exist yet. Owner-only policy applies; thresholds TBD. |
| Start / stop incubation batch (cloud lifecycle record) | Yes (owner-only cloud record via `start_incubation` / owner finish path) | No | No | No | No | No | Cloud record only in v1; `start_incubation` sends no controller command and does not prove physical Start. Physical start/stop is local/operator-channel authority. |
| Start / stop brooder lifecycle | Yes (explicit operator activation via authorized local channel; owner authorization required) | No | No | No (executes validated local request only) | No | No | No auto-start from hatch/day/completion/reset/boot; independent from incubator; `STOP_BROODER` is not system E-stop. No cloud command queue in v1. |
| Manual actuator commands | Yes only through v1 local operator channel/contract with owner authorization and confirmation | No | No | No (does not originate commands; executes local validated commands) | No | No | No cloud-dispatched actuator command in v1. ACK is not physical verification; timeout is outcome unknown. |
| Configuration updates (desired → cached → active) | Yes (edits desired via owner RPC); cannot write active controller config directly | No | No | Polls/caches desired copy; Uno validates and applies atomically; no user authority | No | No (catalog edits presets only, not batch/active config) | `CONFIGURATION_AUTHORITY.md`; explicit versioned/acknowledged readback; invalid config rejected, last-known-good kept. |
| View audit trail | Yes (own batch) | No | No | No | No (preset writes are audited; viewing not granted) | No | Append-only access audit; owner RLS; no secrets in audit/logs. |
| Device telemetry ingest | No | No | No | Yes (own device credential, enabled device, active batch link, schema 2, nonce/replay checks) | No | No | `sensor-ingest` → `ingest_sensor_reading_v2` (service_role only); device key never reaches client role/logs. |
| Preset catalog edits | No (owner settings are per-batch, not global catalog) | No | No | No | Yes — **planned, not live**, species presets only, mandatory reason/audit | Yes in D44 design (catalog included) — **not live** | `admin_upsert_incubator_preset`; server-granted rows only, never self-assigned; no direct table writes; existing TEST seed is local-only. |
| Operations-admin override | No for other owners' batches; owner has own-batch authority only | No | No | No | No (catalog does not include operational override) | **Conflict** — D44 allows overriding one Active batch via `shared_save_batch_settings`; target deny or require explicit owner authorization + audit after owner-approved migration | Must not silently survive. Recommended: remove live-batch override from `operations`; if break-glass kept, require recorded explicit owner authorization, mandatory reason, and audit. |
| Local maintenance / bench actions | No special cloud authority; owner may authorize local operator action per contract | No | No | No | No | No | Physically present maintainer only; audited where supported; no secrets logged; does not grant farm RBAC authority or bypass safety validation. |

## 3. Policy rules and D44 reconciliation

1. **Owner-only operational policy.** Only the per-batch farm owner may edit desired incubator/brooder settings or initiate/stop batch or brooder lifecycle. No other human role may perform these actions for a batch, and there is no global admin role.
2. **Monitor read-only and provisional.** Monitors view only shared batches, may submit a provisional hatch count, and cannot approve results, change settings, manage access, start batches, or control hardware. The batch remains Active until the owner approves; monitor cannot finalize.
3. **Stranger/unverified/anonymous no access.** A verified, non-anonymous email is required. Anonymous sign-in is not used by the production app startup; `incubation_is_verified_user()` also rejects unverified/empty emails and anonymous JWTs.
4. **No global admin.** Signing in as "admin" only exposes owner features for the account's own batches. Demo admin preview screens are memory-only and never an authorization boundary.
5. **Planned catalog scope is narrow.** `incubation_admin_users.scope = 'catalog'` is intended only for species-preset maintenance through `admin_upsert_incubator_preset` with mandatory reason and audit. It must not authorize batch settings, lifecycle, manual actuation, or monitoring access.
6. **Planned `operations` override conflict.** D44 introduced `incubation_admin_users.scope = 'operations'` and made `shared_save_batch_settings` accept `incubation_is_admin('operations')`; migration `20261210090300` also seeds an `operations` grant on TEST (local only). That conflicts with the owner-only decision and with the RBAC reference. **Recommendation:** an additive, tested migration must remove the live-batch override from `shared_save_batch_settings` (owner check only) or otherwise deny it; if the owner later wants a break-glass path, it must require explicit, recorded owner authorization, a mandatory reason, and audit — never a silent admin capability, and never implicit UI access. Do not merely hide buttons.
7. **Local maintenance pathway.** A separate audited maintenance pathway may exist for technical administrators/bench work. It must not grant authority to change farm operating settings or start/stop lifecycle through the application. Emergency physical intervention is a safety procedure, not an app-role exception.
8. **Expected authorization outcomes/errors.** Existing RPC patterns raise explicit errors (`not_authorized`, `invalid_reason`, `invalid_state`, etc.). Denials must be explicit and testable; no privileged fallback.

### 2.1 Preconditions and state rules (source-level behavior to preserve)

| Action class | Precondition enforced server-side | Denied/edge behavior |
| --- | --- | --- |
| Batch visibility | Verified non-anonymous user; `incubation_is_owner(session_id)` or active monitor membership; or owner-select audit | Unclaimed legacy rows (`owner_user_id` NULL) stay read-only; stranger/anon denied by RLS/RPC |
| Monitor invitation/acceptance | Owner invokes invite; invitee verified email matches normalized invitation; max 5 pending/active; 7-day expiry; lazy expiry sweep on next invite | Pending/active slot reserved; expired/revoked/declined denied at accept; history retained |
| Result submission/approval | Monitor: active monitor, batch Active; Owner: owner, batch Active; owner-recorded result final immediately; one open result per session | Completed/corrected session never overwritten/reopened; monitor approval denied |
| Settings write | Owner (or currently D44 `operations` admin — conflicted); verified non-anonymous; owned batch locked `FOR UPDATE`; batch must be `Active`; reason 10–500 chars; finite server ranges | Non-Active rejected (`invalid_state`); missing/invalid reason rejected; direct table/column writes revoked |
| Batch Start (cloud) | Verified non-anonymous; one Active batch per owner; valid species/quantity 1–24/dates/settings ranges; preset fallback only for turning/lockdown; creates ownership and per-batch settings atomically | No physical Start command; existing legacy single-active guard may reject; no project-wide single-active index created |
| Device ingest/poll | Known enabled device key hash; exactly one active link (ingest: link to requested Active batch; settings: exactly one active link); timestamp within ±15 min; fresh nonce; schema/body validation | Fail closed with mapped 400/401/403/409/503; collisions return conflict/idempotent result; no owner/internal UUIDs returned |
| Preset catalog edit | Planned `incubation_is_admin('catalog')` (server-granted, not self-assignable); reason 10–500 chars; defensive bounds; unique normalized species | Direct client table/sequence writes revoked; audit row in same transaction |
| Local operator command | Owner authorization per v1 contract; local validation/expiry/idempotency; no cloud relay | Not a Supabase RBAC grant; never bypasses safety limits |

## 4. Server-side enforcement requirements

- **RLS and RPC checks are the boundary.** All client writes to settings, results, memberships, presets, and lifecycle use `SECURITY DEFINER` RPCs with explicit verification: `incubation_is_verified_user()`, `incubation_is_owner(session_id)`, `incubation_can_read(session_id)`, monitor checks, and (for planned scopes) `incubation_is_admin(scope)`. Direct table write grants/policies are revoked; presets are SELECT-only for clients; `active_settings` writes are RPC-only.
- **Reasons and audit.** Settings/preset writes require a reason of 10–500 characters stored in `incubation_access_audit.detail` in the same transaction as the write. Access changes, result actions, and lifecycle records are attributable to the verified actor. Audit rows never contain device keys, tokens, passwords, anon/service keys, or other secrets.
- **No UI-only security.** Flutter role labels (e.g., `_access_role` from membership/ownership reads) are presentation hints only. Hiding a button is never sufficient; the backend re-checks role/ownership under row locks, and device RPCs re-check device identity/link/status/nonce.

### 4.1 Enforcement map (source-level entry points)

| Domain | Entry point | Authorization / data boundary |
| --- | --- | --- |
| Ownership/monitor reads | RLS on `incubator_sessions`, `active_settings`, `incubation_access_audit`; helpers `incubation_is_owner`, `incubation_is_active_monitor`, `incubation_can_read` | Owner sees own batches; monitor only shared batches; audit owner-only; `anon` no table access |
| Results/access | `shared_submit_result`, `shared_review_result`, `shared_invite_monitor`, `shared_revoke_monitor`, `shared_accept_invitation`, `shared_list_access` | Verified account; ownership/monitor checks; owner-only review/invite/revoke; attributable audit/notifications |
| Batch settings | `active_settings` SELECT policy `active_settings_select_batch`; writes via `shared_save_batch_settings`; reads via `shared_get_batch_settings`; device read via `read_device_settings_v2` (service_role) | Table/column write grants revoked; owner check (plus conflicted operations admin) with lock; mandatory reason; audit `batch_settings_saved`, `batch_started` |
| Presets | `incubator_presets` SELECT-only for authenticated; `admin_upsert_incubator_preset` SECURITY DEFINER | Planned `catalog`/`operations` admin check; reason/audit `preset_saved`; `incubation_admin_users` RLS deny + no client grants |
| Device telemetry | `sensor-ingest` → `ingest_sensor_reading_v2` (service_role) | Device key hash, enabled device, active batch link, nonce/replay, schema 2; no human caller path |
| Device settings poll | `device-settings` → `read_device_settings_v2` (service_role) | Device key hash, enabled device, exactly one active link to Active batch, nonce/replay, api 2; secret-free response |
| Cloud command queue | None in v1 | No table/route/RPC/dispatcher; `bridge-sync` rejects control operations |

- **No secrets in logs.** Device keys, Wi-Fi passwords, anon/service keys, and tokens must not be logged by Edge Functions, firmware, portal, or app; device RPCs are `service_role` only and Edge Functions never compare secrets as database privilege.
- **State rules server-side.** Owner settings require an owned Active batch; completion is final and cannot reopen; results require Active state; one active device link per device; replay nonce/timestamp window enforced (reuse/expiry cleanup is a known gap). These belong in the backend, not only the client.
- **Physical actuator control is not a current backend capability.** No Supabase table/route/RPC or cloud command queue dispatches actuator or brooder commands in this increment. Draft `supabase/drafts/v2-start-stop/` remains unapplied reference; `bridge-sync` rejects control operations.

### Current app auth/role model gaps observed in source

- `AuthGate` enforces a locally verified, non-anonymous session before private UI; role/ownership enforcement still depends on server RLS/RPC. Screens such as Finish Batch check `_access_role == 'owner'` for UX, while the server re-checks via RPC.
- `incubation_is_admin('operations')` currently satisfies `catalog` checks and `shared_save_batch_settings`; `incubation_admin_users` has RLS deny and no client grant, but the live-batch override remains an open policy conflict.
- Brooder tables, settings, lifecycle RPCs, and brooder authorization do not exist anywhere in the backend; brooder UI/layout is delegated to Kath and must bind to this authorization contract once implemented.
- Existing device-facing functions: `sensor-ingest` requires `schema_version: 2` and `X-Device-Key`; `device-settings` accepts `X-Device-Key` or legacy alias `X-Device-Token` (rejects conflicting pair), request `schema_version: 1`, response `api_version: 2`; `bridge-sync` is local candidate `api_version: 1`.
- Legacy/old data model: pre-existing unclaimed `incubator_sessions` rows (`owner_user_id` NULL) remain read-only until separately authorized assignment; no client claim path.

### TEST vs production state (honest)

- RBAC summary states owner/monitor rules are enforced on TEST (`smarthatch-test`, `zbwntspdecngnicllwlw`); D44/admin/device migrations and functions are written locally only and **not applied/deployed** per D44 headers; snapshot README claims TEST migrations/functions are deployed. These records conflict and hosted state is **unverified**.
- Production (`egg incubator`, `suopuhgtwyqkpupzvdng`) still runs older permissive policies and is out of bounds for this work; production MAIN remains untouched.
- No hardware or physical control exists from any role yet; a cloud role never proves physical actuator state. TEST-only planning applies; hosted verification belongs to a separately authorized step.

## 5. Open authorization questions and conflicts

1. **D44 `operations` scope.** Must be reconciled in an additive, owner-approved migration. Current `operations` satisfies `catalog` and permits `shared_save_batch_settings` on any Active batch via `incubation_is_admin('operations')`. Do not leave it silently surviving. Options and recommendation are in §5.1.
2. **Farm-owner identity.** Confirmed 2026-12-29: the per-batch `owner` role is the farm owner, not the platform owner. Platform/Syntaxure ownership does not grant farm operational authority.
3. **Monitor provisional result detail.** Confirm the exact UI/API behavior for returning/disapproving, re-submission, and "Waiting for owner confirmation" wording remains as specified; confirm monitor cannot view audit/access list or owner's other batches.
4. **Device key rotation.** Not in scope for this increment; portal re-provisioning/NVS replacement exists as operational recovery, but no rotation API/UI is approved. Alias `X-Device-Token` is legacy compatibility only with deprecation policy (see `CONFIGURATION_AUTHORITY.md`), not a second credential.
5. **Planned catalog scope.** Confirm who may be granted `catalog` (technical catalog maintainer vs farm roles), confirm it is limited to species presets, and confirm whether catalog editors may view preset audit entries (currently no grant).
6. **Local maintenance audit.** Define where local bench/diagnostic actions are recorded and who is authorized; confirm it never grants farm operational authority or cloud bypass.
7. **Brooder persistence and authorization.** Brooder lifecycle/settings remain local-first in this increment; future cloud persistence requires separate owner approval of event semantics and authorization. Brooder UI layout is Kath's decision, not an authorization change.
8. **Hosted TEST verification.** Verify actual TEST migration/RLS/RLS-function state separately when authorized; resolve README vs D44-header conflict. Production MAIN remains untouched.
9. **Physical safety approval.** Mary Charlyn Aguirre's sign-off is a physical safety gate, not an app role; heater-connected operation remains blocked until approval and evidence exist.

### 5.1 D44 `operations` scope reconciliation options

| Option | Description | Assessment |
| --- | --- | --- |
| **A — Remove override (recommended)** | Additive migration changes `shared_save_batch_settings` to require `incubation_is_owner(p_session_id)` only; no live-batch override in `operations` scope; scope may remain catalog-only or be retired. | Cleanest match to "farm owner only"; simplest to test; no admin/seed path can bypass ownership. |
| **B — Explicit break-glass** | Keep a tightly scoped override only when the owner records explicit authorization, mandatory reason, audit, and visible attribution; separate RPC or flag, never implicit. | Acceptable only with explicit owner approval of the exception and tests; must never allow unlogged/silent override; likely conflicts with strict owner-only policy unless limited to support recovery. |
| **C — Leave as-is** | Keep current D44 behavior. | **Rejected:** conflicts with the owner decision and RBAC reference; must not survive silently. |
