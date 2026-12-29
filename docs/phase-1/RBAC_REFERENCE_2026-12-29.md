# SmartHatch Access Control (RBAC) Reference

- **Date:** 2026-12-29
- **Source:** RBAC structure supplied by Master Jeff from Kath
- **Status:** Reference context for Phase 2 authorization/contract design. Hosted deployment state remains subject to separate verification.

## Model summary

SmartHatch uses a per-incubation access model with three human roles plus a separate device identity for hardware.

### Owner

- One owner per batch: the verified account that created/owns the incubation.
- Full control of their own batch: view it, record the hatch result (final immediately), edit batch settings while Active.
- Invites and revokes monitors (up to 5 pending/active per batch; invitations expire after 7 days).
- Sole authority to approve, disapprove, or return a monitor's submitted result.
- Sees the access list and audit trail; receives owner notifications.
- This per-batch owner role is the "farm owner" role referenced in owner decisions.

### Monitor

- Invited by the owner using a verified email; must accept.
- Sees only batches explicitly shared with them, never the owner's other batches.
- Can submit a provisional hatch count while the batch is Active.
- Cannot approve/complete a batch, change settings, manage access, start batches, or control hardware.
- The batch stays Active and shows "Waiting for owner confirmation" until the owner approves.

### Stranger / unverified / anonymous

- No access at all.
- A verified, non-anonymous email is required; enforcement is server-side (RLS + RPCs), not merely hidden buttons.

### No global admin role

- There is no application-wide admin in the model.
- Signing in as "admin" only exposes owner features for the owner's own batches.
- Admin screens currently in the app/website are demo-only.

### Planned server-side scopes (not live)

- `incubation_admin_users` grant with `catalog` scope: edit species presets.
- `operations` scope: may also override settings on one Active batch.
- Server-granted only; a required reason is logged to an audit trail.
- These scopes are planned/not live per this RBAC summary and must be reconciled with Master Jeff's "farm owner only" policy for operational settings and lifecycle actions.

### Device identity

- Each ESP32 board authenticates with its own per-device key stored hashed server-side; it is not a user account.
- Device identity has no human role and cannot perform user/owner actions.

## Honest deployment status per RBAC summary

- Design approved November 2026.
- Owner/monitor rules are enforced on the TEST Supabase project (`smarthatch-test`, project ref `zbwntspdecngnicllwlw`).
- Production (`egg incubator`, `suopuhgtwyqkpupzvdng`) still runs older permissive policies and is out of bounds for this work.
- Admin scopes and device credentials are written locally but not deployed according to the RBAC summary. This conflicts with snapshot README claims that TEST migrations/functions are deployed; verify hosted state separately when authorized.
- No hardware or physical control exists from any role yet.

## Phase 2 policy constraint

Master Jeff's owner decision remains authoritative: **farm owner (per-batch owner) only** may change desired incubator/brooder settings and initiate/stop batch or brooder lifecycle. The planned `operations` scope's ability to override an Active batch's settings conflicts with that rule and must be resolved in Phase 2 authorization design. Hiding UI controls is not sufficient; enforcement must be server-side (RLS/RPC). A separate audited technical-maintenance pathway may exist but must not grant farm operational authority unless the owner explicitly approves it.
