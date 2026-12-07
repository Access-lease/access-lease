# SynapsVault Contracts — Interface Reference

This document is the source-of-truth reference for the public interface,
storage layout, events and error codes of each contract in this workspace.
Keep it in sync with the code: any change to a contract's public interface,
storage or error codes must update this file in the same pull request.

- [Common conventions](#common-conventions)
  - [Upgrades and migration](#upgrades-and-migration)
  - [Access-control matrix](#access-control-matrix)
- [vault-registry](#vault-registry)
- [access-lease](#access-lease)
- [subscription](#subscription)

---

## Common conventions

| Topic | Convention |
|---|---|
| Amounts | `i128` USDC stroops (7 decimals). Always strictly positive. |
| Time | Ledger sequence numbers (`u32`). ~5 s per ledger, 17,280 ledgers ≈ 1 day. |
| Expiry boundary | `expires_at` is **exclusive**: a lease or subscription is valid while `expires_at > ledger.sequence()`. On the ledger whose sequence equals `expires_at` the grant is already expired. This applies uniformly to `access-lease` and `subscription`. |
| Admin | A single admin address held in instance storage, set once by `init`. In production this is the backend platform wallet. |
| `init` | One-time. A second call fails with `AlreadyInitialised` — it can never overwrite the admin. `init` does not require the admin's signature, so deploy and init in the same pipeline run. |
| Admin rotation | `set_admin(new_admin)` on `access-lease` and `subscription`, gated by the current admin. |
| Upgrades | `upgrade(new_wasm_hash)` — admin-only; storage is preserved. |
| Versioning | `get_version()` returns the version recorded at `init` (crate version); `is_compatible` differs between contracts — see [Version compatibility checks](#version-compatibility-checks). |
| Errors | Every fallible entrypoint returns `Result<_, Error>`. Codes are **per-contract and stable**: each contract has its own independent enum, codes are never renumbered, and the same concept may have a different code in different contracts. Never hard-code a numeric code across contracts — see [Error code numbering](#error-code-numbering). |
| Events | Defined as `#[contractevent]` types (so they appear in the contract spec and generated bindings). Topics start with a fixed symbol; data is a single value. Unit tests (`events_have_documented_shape`) pin the wire format. |
| Cross-contract calls | Contracts in this workspace are **independent**: none of them performs a cross-contract call to another SynapsVault contract. Each contract validates only its own inputs and trusts the admin/backend to supply consistent identifiers. See [Cross-contract trust model](#cross-contract-trust-model). |

### Roles

| Role | Capabilities |
|---|---|
| **Admin** | Initialise-time owner. Upgrades contracts, rotates itself, grants/extends/revokes leases, subscribes/renews subscribers. |
| **Creator** (`vault-registry`) | Registers resources and is the only one able to mutate them; may transfer ownership. |
| **Publisher** (`subscription`) | Creates and deactivates their own plans. |
| **Buyer / Subscriber** | Holds leases/subscriptions; a subscriber can cancel their own subscription. |
| **Anyone** | All read-only entrypoints (`get`, `list`, `is_valid`, `is_active`, …) are permissionless. |

### Access-control matrix

Every mutating entrypoint and the signer it requires. The full matrix with
corresponding test names — including tests for rejection of unauthorised
callers — lives in [`SECURITY_AUDIT.md` § 2](../SECURITY_AUDIT.md#2-access-control-matrix-verified-by-tests).

| Entrypoint | Required signer |
|---|---|
| `vault-registry::register` | `creator` |
| `vault-registry::set_price` / `update_metadata` / `set_tags` | Stored creator |
| `vault-registry::set_listed` / `delist` | Stored creator |
| `vault-registry::propose_transfer` | Stored creator |
| `vault-registry::accept_transfer` | Proposed new creator |
| `vault-registry::cancel_transfer` | Stored creator |
| `vault-registry::upgrade` / `migrate` | Admin |
| `access-lease::grant_lease` / `extend_lease` / `revoke_lease` / `revoke_leases` | Admin |
| `access-lease::set_admin` / `propose_admin` / `accept_admin` / `cancel_admin_proposal` | Current admin (or pending admin for `accept_admin`) |
| `access-lease::upgrade` / `migrate` | Admin |
| `subscription::subscribe` / `renew` | Admin |
| `subscription::create_plan` / `deactivate_plan` / `transfer_plan` | Publisher |
| `subscription::cancel` | Subscriber |
| `subscription::set_admin` / `upgrade` / `migrate` | Admin |
| `*::init` | None — see [SV-12](../SECURITY_AUDIT.md#1-findings) |
| All `get*` / `is_valid` / `is_active` / `list` reads | None (permissionless) |
| `access-lease::lease_status` / `check_leases` / `extend_instance_ttl` | None (permissionless) |
| `subscription::sub_status` / `check_subscriptions` | None (permissionless) |

### Version compatibility checks

`is_compatible` has the same name in every contract but answers a **different
question** in `vault-registry` than in `access-lease` and `subscription`. Do not
call them interchangeably.

| | `vault-registry` | `access-lease`, `subscription` |
|---|---|---|
| Signature | `is_compatible(version: String) -> bool` | `is_compatible() -> bool` |
| Input | A version string **supplied by the caller** | None — reads the version **stored in the contract** |
| Compared against | The running WASM's compile-time version | The running WASM's compile-time version |
| Rule | `major.minor` prefixes are equal (patch is ignored) | Exact string equality (`major.minor.patch`) |
| Returns `false` when | The input is empty, longer than 32 bytes, not of the form `X.Y.Z` with numeric components (e.g. `"0.1"`, `"0.1."`, `"0.1.2.3"`), or has a different `major.minor` | No version is stored (never initialised), or the stored version differs in any component |
| Question it answers | "Is a client/tool built against `version` compatible with this registry?" | "Does this deployment's stored state match the code now running?" |

Examples, assuming the compiled version is `0.2.1`:

| Call | Result |
|---|---|
| `vault-registry::is_compatible("0.2.0")` | `true` — same `0.2` |
| `vault-registry::is_compatible("0.3.0")` | `false` |
| `access-lease::is_compatible()` with stored `0.2.0` | `false` — patch differs |
| `access-lease::is_compatible()` with stored `0.2.1` | `true` |

How to use them:

- **vault-registry** — call it off-chain with the version your client, SDK or
  indexer was built for (for example the version recorded in
  `deployed/contract-ids.env`). It does not look at storage, does not depend
  on `init`, and is unaffected by `upgrade`/`migrate`.
- **access-lease / subscription** — call it after a deployment or upgrade to
  detect a stale deployment. It returns `false` right after `upgrade` (the
  stored version is not updated by `upgrade`) until the admin runs `migrate`,
  and `false` on a contract that was never initialised.

Because the rules differ, a patch-only upgrade makes `access-lease` and
`subscription` report `false` until `migrate` runs, while `vault-registry`
keeps accepting clients on the same `major.minor`.

### Error code numbering

Each contract defines its **own** `Error` enum. The numbering is intentionally
per-contract rather than shared: a contract's codes are part of its public
interface and are stable (never renumbered), so aligning them across contracts
would require a breaking renumbering of at least one contract. Codes are
therefore only meaningful relative to a specific contract — clients, SDKs and
indexers must map a code to a name using the table for the contract they are
calling, never assume a shared numbering, and never hard-code a numeric code
across contracts.

The same concept can have a different code in each contract. Shared concepts:

| Concept | vault-registry | access-lease | subscription |
|---|---|---|---|
| `AlreadyInitialised` | 8 | 7 | 9 |
| `NotInitialised` | 7 | 5 | 8 |
| `NotAdmin` | 6 (reserved) | 1 (reserved) | — |
| `NotFound` | 2 | — (uses `LeaseNotFound`) | 2 (`PlanNotFound`) |
| `InvalidPrice` | 3 | — | 7 |
| `InvalidResourceId` / `InvalidPlanId` | 10 (`InvalidResourceId`) | 9 (`InvalidResourceId`) | 12 (`InvalidPlanId`) |

New codes added in this release:

| Concept | access-lease | subscription |
|---|---|---|
| `BatchTooLarge` | 12 | 14 |
| `NoPendingProposal` | 13 | — |
| `AdminProposalExpired` | 14 | — |
| `AlreadyAdmin` | 15 | — |
| `AlreadyPendingAdmin` | 16 | — |

Notes:

- `NotAdmin` is reserved in `vault-registry` and `access-lease` and never
  returned: admin-gated entrypoints call `admin.require_auth()`, so a failed
  authorisation traps instead of returning a code. `subscription` has no
  `NotAdmin` variant.
- Codes are not contiguous: gaps (for example `access-lease` has no 7,
  `subscription` has no 1 or 11) are intentional and must not be filled in,
  because doing so would renumber nothing but would still change the enum's
  discriminants if variants were reordered. Treat the numbers as fixed.
- The per-contract tables in each [Errors](#vault-registry-errors) section are
  authoritative; this table is a cross-reference only.

### Cross-contract trust model

SynapsVault contracts are deployed and operated as a set but are **not wired
together on-chain**. In particular, `access-lease` does **not** call
`vault-registry` to verify that a `resource_id` exists before granting a lease.

This is a deliberate decision, not an oversight:

- **Trusted admin.** `grant_lease` / `extend_lease` are admin-only. The admin is
  the backend platform wallet, which is the same actor that registers resources
  in `vault-registry`. It is expected to only grant leases for resources it has
  registered.
- **No coupling / no upgrade hazard.** A cross-contract call would hard-code the
  `vault-registry` contract id into `access-lease`, coupling their deployments
  and upgrade paths, and would add a re-entrancy / failure surface for a check
  that the trusted caller already guarantees.
- **Cheap off-chain verification.** Any party can independently confirm a
  resource exists via the permissionless `vault-registry::exists(id)` read, so
  the invariant is verifiable without an on-chain check.

Consequence: a lease may reference a `resource_id` that is not (or no longer)
registered. Consumers should treat `access-lease` as the authority on *lease*
existence and `vault-registry` as the authority on *resource* existence, and
check both when both matter.

### Upgrades and migration

All three contracts expose the same two admin-gated entrypoints for changing
code: `upgrade(new_wasm_hash)` and `migrate()`. Both require the stored admin's
signature and fail with `NotInitialised` before `init`.

**What `upgrade` does**

- Replaces the contract's WASM with `new_wasm_hash` (which must already be
  uploaded) via `update_current_contract`. The new code runs from the next
  invocation onwards; the rest of the `upgrade` call still runs the old code.
- Emits `("upgrade",)` with the new WASM hash.

**What `upgrade` preserves**

- The contract ID, so clients and the backend keep using the same address.
- All storage — instance, persistent and temporary — exactly as it was. That
  includes the admin, every resource, lease, plan and subscription, and the
  stored version string.
- Entry TTLs. `upgrade` does not extend the TTL of persistent entries.

**What `upgrade` does *not* do**

- **It does not update the stored version.** `get_version()` keeps returning
  the version written at `init` (or by the last `migrate`) until `migrate` is
  called. On `vault-registry`, `version()` already reports the new compiled
  version while `get_version()` still reports the old one.
- **It does not migrate data.** Stored values are decoded with the new code's
  types. A layout change to a stored type (for example adding, removing or
  reordering fields of `Resource`, `Lease`, `Plan` or `Subscription`, or
  changing a `DataKey` variant) makes existing entries unreadable, and calls
  that read them will trap. There is no automatic conversion.
- It does not re-run `init`, change the admin, or reset error codes.

**What `migrate` does**

- Writes the running WASM's compile-time version into the stored `Version`
  slot, so `get_version()` (and `is_compatible()`) reflect the new code, and
  extends the instance TTL.
- It is idempotent: calling it again just re-writes the same version.
- It does not transform any stored data. `access-lease` emits
  `("migrate",)` with the new version; `vault-registry` and `subscription`
  emit no event.

**Upgrade procedure**

1. Upload the new WASM and get its hash (see README → Upgrades).
2. Call `upgrade(new_wasm_hash)` as the admin.
3. Call `migrate()` as the admin, in a separate transaction, so the stored
   version matches the running code.
4. Check `get_version()` and read a few existing entries to confirm they still
   decode.

**Changing a stored type safely**

Because nothing is migrated automatically, a release that changes a stored
type must either keep the old encoding readable (for example by storing the
new shape under a new `DataKey` and falling back to the old key on read), or
ship explicit migration logic in the new WASM that rewrites old entries.
Test the upgrade against existing data on testnet before mainnet.

**Rolling back** is another `upgrade` to the previous WASM hash, followed by
`migrate`. It is only safe if the newer code has not written entries in a
layout the older code cannot decode.

---

## access-lease

Time-limited access grants. The backend issues a `Lease` with an `expires_at`
ledger; any party can verify access with a single permissionless read.

### Lifecycle Diagram

```mermaid
sequenceDiagram
    participant Buyer
    participant Backend
    participant AccessLeaseContract as access-lease Contract
    participant ThirdParty

    Buyer->>Backend: Pays x402/USDC
    Backend->>AccessLeaseContract: grant_lease(resource_id, buyer, duration_ledgers)
    AccessLeaseContract-->>Backend: Lease granted
    ThirdParty->>AccessLeaseContract: is_valid(resource_id, buyer)
    AccessLeaseContract-->>ThirdParty: true (if active)
```

### Data

```rust
pub struct Lease {
    pub resource_id: String,
    pub buyer: Address,
    pub granted_at: u32,       // ledger of grant
    pub expires_at: u32,       // exclusive
    pub duration_ledgers: u32, // as originally requested
}

/// Stored in instance storage under DataKey::PendingAdmin.
pub struct PendingAdminProposal {
    pub pending_admin: Address, // nominee
    pub deadline: u32,          // last ledger (inclusive) on which acceptance is valid
}
```

A lease is valid iff it exists and `expires_at > ledger.sequence()`.

A pending admin proposal is accepted while `ledger.sequence() <= deadline`; after the deadline `accept_admin` returns `AdminProposalExpired` (#211).

| Constant | Value |
|---|---|
| `MAX_RESOURCE_ID_LEN` | 64 bytes |
| `MAX_BATCH_SIZE` | 50 |
| `ADMIN_PROPOSAL_TTL_LEDGERS` | `30 * 17_280` (≈ 30 days) |

### Functions

| Function | Auth | Returns | Errors |
|---|---|---|---|
| `init(admin)` | — (one-time) | `()` | `AlreadyInitialised` |
| `admin()` | — | `Address` | `NotInitialised` |
| `set_admin(new_admin)` | Admin | `()` | `NotInitialised` |
| `propose_admin(pending_admin)` | Admin | `()` — no-op if `pending_admin` equals the current admin (`AlreadyAdmin`) or the already-pending admin (`AlreadyPendingAdmin`) (#213) | `NotInitialised`, `AlreadyAdmin`, `AlreadyPendingAdmin` |
| `accept_admin(pending_admin)` | Pending admin | `()` | `NotInitialised`, `NoPendingAdmin`, `NotPendingAdmin`, `AdminProposalExpired` |
| `cancel_admin_proposal()` | Admin | `()` | `NotInitialised`, `NoPendingProposal` |
| `pending_admin()` | — | `Option<Address>` | — |
| `pending_admin_proposal()` | — | `Option<PendingAdminProposal>` — includes the acceptance deadline (#211) | — |
| `grant_lease(resource_id, buyer, duration_ledgers)` | Admin | `Lease` | `NotInitialised`, `InvalidDuration`, `AlreadyActive`, `InvalidResourceId` |
| `grant_leases(requests)` | Admin | `Vec<Lease>` | `NotInitialised`, `InvalidDuration` (empty batch), `BatchTooLarge` (> `MAX_BATCH_SIZE`), `AlreadyActive`, `InvalidResourceId` |
| `extend_lease(resource_id, buyer, extra_ledgers)` | Admin | `Lease` | `NotInitialised`, `InvalidDuration`, `LeaseNotFound` |
| `revoke_lease(resource_id, buyer)` | Admin | `()` | `NotInitialised`, `LeaseNotFound` |
| `revoke_leases(pairs)` | Admin | `()` | `NotInitialised`, `InvalidDuration` (empty batch), `BatchTooLarge` (> `MAX_BATCH_SIZE`); missing/duplicate entries silently skipped |
| `is_valid(resource_id, buyer)` | — | `bool` | — |
| `get_lease(resource_id, buyer)` | — | `Lease` (even if expired; `LeaseNotFound` if revoked) | `LeaseNotFound` |
| `lease_status(resource_id, buyer)` | — | `LeaseStatus` — `Missing`, `Active(remaining)`, or `Expired` | — |
| `check_leases(queries)` | — | `Vec<LeaseStatus>` — index-aligned with input | `InvalidDuration` (empty batch), `BatchTooLarge` (> `MAX_BATCH_SIZE`) |
| `extend_instance_ttl()` | — (permissionless) | `()` — bumps instance TTL for keeper use | — |
| `get_version()` | — | `String` | — |
| `is_compatible()` | — | `bool` — stored version == compiled | — |
| `upgrade(new_wasm_hash)` | Admin | `()` | `NotInitialised` |
| `migrate()` | Admin | `()` — refreshes the stored version after `upgrade` | `NotInitialised` |

### Semantics

- `grant_lease` rejects a zero duration and any duration whose expiry would
  overflow `u32`. An expired lease may be replaced by a new grant.
- **`granted_at` is preserved on re-grant (fixes #206).** When an expired lease
  is replaced by a new grant, `granted_at` is kept from the original record so
  that callers can always trace the first issuance date. `expires_at` and
  `duration_ledgers` are always set from the new call.

  *Expire-then-regrant example:*

  | Ledger | Action | `granted_at` | `expires_at` |
  |---|---|---|---|
  | 1000 | `grant_lease(res, buyer, 500)` | 1000 | 1500 |
  | 1500 | lease expired | — | — |
  | 2000 | `grant_lease(res, buyer, 300)` | **1000** (preserved) | 2300 |

  The original `granted_at = 1000` is kept across the re-grant at ledger 2000.

- `grant_lease` does **not** verify that `resource_id` exists in
  `vault-registry`; see [Cross-contract trust model](#cross-contract-trust-model).
- `extend_lease` computes `max(expires_at, now) + extra_ledgers`, so an expired
  lease restarts from the current ledger. Zero / overflowing extensions are rejected.
- `revoke_lease` deletes the record. After a revocation there is no prior-lease
  record to inherit `granted_at` from, so a subsequent `grant_lease` on the
  same `(resource_id, buyer)` pair sets a fresh `granted_at`.
- **`propose_admin` guards (fixes #213):** `propose_admin` is a no-op (returns
  an error) when the nominee is the current admin (`AlreadyAdmin`) or is already
  the pending admin (`AlreadyPendingAdmin`). A genuine replacement (A→B, then
  A→C) is still accepted and emits a `proposeadmin` event for C.
- **Admin proposal deadline (fixes #211):** `propose_admin` stores a deadline
  of `ledger.sequence() + ADMIN_PROPOSAL_TTL_LEDGERS` alongside the nominee.
  `accept_admin` checks `ledger.sequence() <= deadline`; if the deadline has
  passed it returns `AdminProposalExpired`. The deadline is exposed via the
  permissionless `pending_admin_proposal()` read so clients can display the
  expiry time.

#### PendingAdmin storage layout change (migration note)

The `PendingAdmin` instance-storage entry previously held a bare `Address`.
It now holds a `PendingAdminProposal { pending_admin: Address, deadline: u32 }`.

**Impact on existing deployments:** if a deployment has an outstanding pending
admin proposal stored as a bare `Address` before this upgrade, `accept_admin`
and `cancel_admin_proposal` will fail to decode the old entry and trap.
**Migration procedure:**

1. Before upgrading: either complete or cancel any outstanding proposal using
   the old code.
2. Upload the new WASM and call `upgrade` + `migrate`.
3. Issue a fresh `propose_admin` if rotation was intended.

If completing the old proposal before upgrade is not possible, call
`set_admin(new_admin)` after the upgrade to bypass the broken proposal slot —
`set_admin` removes `PendingAdmin` before writing the new admin, clearing the
corrupt entry.

- **`lease_status` (fixes #215)** returns a `LeaseStatus` enum with three
  variants:

  | Variant | Meaning | `remaining_ledgers` |
  |---|---|---|
  | `Missing` | No record exists (never granted or revoked) | — |
  | `Active(remaining)` | Lease is live; `remaining = expires_at - ledger.sequence()` | > 0 |
  | `Expired` | Record exists but `expires_at ≤ ledger.sequence()` | 0 |

  `Active` and `Expired` both extend the persistent-entry TTL, matching
  `is_valid` and `get_lease`. `lease_status` is permissionless.

  *Expiry boundary:* a lease with `expires_at == ledger.sequence()` returns
  `Expired`, not `Active` — consistent with the exclusive-boundary rule.

- **`check_leases` (fixes #216)** accepts a `Vec<(resource_id, buyer)>` of up
  to `MAX_BATCH_SIZE` (50) queries and returns a `Vec<LeaseStatus>` that is
  index-aligned with the input. Missing entries return `Missing` rather than an
  error. The cap keeps every call within the per-transaction ledger-entry
  budget; callers with more than 50 pairs should paginate.

- **`revoke_leases` (fixes #217)** accepts a `Vec<(resource_id, buyer)>` of up
  to `MAX_BATCH_SIZE` (50) pairs and revokes each. Missing entries are silently
  skipped (no error, no event). Duplicate pairs are also silently handled: the
  first occurrence removes the record; subsequent occurrences find it absent and
  skip. A `revoke` event is emitted for each entry that is actually removed.
  Empty and oversized batches are rejected before any write.

### Instance TTL maintenance (fixes #218)

Instance storage holds the admin address and version string. Its TTL is bumped
as a side-effect of every admin-gated write call (`grant_lease`,
`extend_lease`, `revoke_lease`, `revoke_leases`, `set_admin`, etc.).

**During read-heavy phases** — many `is_valid`, `get_lease`, `lease_status`,
or `check_leases` calls with no writes — the instance entry is not touched, so
its TTL drifts down. If the instance entry archives, every subsequent call,
including reads, will fail with a host-level trap until the instance is
restored.

**Mitigation: `extend_instance_ttl()`**

This permissionless entrypoint bumps the instance TTL to `PERSISTENT_TTL` (90
days). It requires no authorisation and costs one instance-storage read and
bump. An off-chain keeper process (cron job, monitoring bot) should call it
periodically — typically once per day — whenever the contract is operating in a
read-only phase.

| TTL extended by | Instance TTL | Persistent lease TTL |
|---|---|---|
| `grant_lease` / `extend_lease` / `revoke_lease` / `revoke_leases` / admin calls | ✓ | ✓ |
| `is_valid` / `get_lease` / `lease_status` / `check_leases` | ✗ | ✓ |
| `extend_instance_ttl` | ✓ | ✗ |

**Recommended keeper schedule:**

Call `extend_instance_ttl` at least once every `PERSISTENT_TTL - PERSISTENT_TTL_THRESHOLD`
ledgers (~1 day, see TTL constants in `lib.rs`). For safety, once per day is
the recommended cadence. The call is idempotent and cheap.

### Storage

| Key | Storage | Value | TTL |
|---|---|---|---|
| `Admin` | instance | `Address` | instance bumped to 90 days on admin calls |
| `Version` | instance | `String` | — |
| `PendingAdmin` | instance | `PendingAdminProposal { pending_admin: Address, deadline: u32 }` | — (cleared on accept or cancel) |
| `Lease(resource_id, buyer)` | persistent | `Lease` | bumped to 90 days on write |

### Events

| Topics | Data |
|---|---|
| `("init",)` | admin |
| `("setadmin",)` | new admin |
| `("proposeadmin",)` | pending admin |
| `("acceptadmin",)` | new admin |
| `("canceladmin",)` | cancelled pending admin address |
| `("grant", resource_id, buyer)` | `expires_at` |
| `("extend", resource_id, buyer)` | new `expires_at` |
| `("revoke", resource_id, buyer)` | `()` |
| `("upgrade",)` | new wasm hash |
| `("migrate",)` | new stored version |

### Errors

Codes are specific to this contract; see [Error code numbering](#error-code-numbering)
for how they compare with the other contracts.

| Code | Name | Meaning |
|---|---|---|
| 1 | `NotAdmin` | Reserved. Never returned: admin-gated entrypoints call `admin.require_auth()`, so a failed authorisation traps (panics) instead of returning this code. |
| 2 | `LeaseNotFound` | No lease for the pair. |
| 3 | `AlreadyActive` | A non-expired lease already exists for the pair. |
| 4 | `InvalidDuration` | Duration is zero or the resulting expiry overflows `u32`. Also returned when `grant_leases` receives an empty batch. |
| 5 | `NotInitialised` | Admin-only call before `init`. |
| 7 | `AlreadyInitialised` | `init` called twice. |
| 8 | `LeaseExpired` | The lease has already expired; there is nothing to revoke. |
| 9 | `InvalidResourceId` | Resource id is empty or > 64 bytes. |
| 10 | `NoPendingAdmin` | Admin acceptance called with no pending proposal. |
| 11 | `NotPendingAdmin` | Address is not the proposed admin. |
| 12 | `BatchTooLarge` | `grant_leases` received more than `MAX_BATCH_SIZE` (50) requests. |
| 13 | `NoPendingProposal` | `cancel_admin_proposal` called with no pending proposal. |
| 14 | `AdminProposalExpired` | `accept_admin` called after the proposal deadline has passed (`ledger.sequence() > deadline`). |
| 15 | `AlreadyAdmin` | `propose_admin` called with an address that is already the current admin. |
| 16 | `AlreadyPendingAdmin` | `propose_admin` called with an address that is already the pending admin (re-nomination). |
