<div align="center">
  <h1>SynapsVault: Access Lease</h1>
  <p><strong>Time-limited access grants on Soroban / Stellar</strong></p>
  <p>
    <img src="https://img.shields.io/badge/soroban--sdk-v29-7D00FF" alt="soroban-sdk v29">
    <img src="https://img.shields.io/badge/Rust-1.91%2B-orange" alt="Rust">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT">
  </p>
</div>

---

## Overview

`access-lease` sells **time**, not content. A lease is a record that says "this
buyer may read this resource until ledger N". Enforcement happens where the
payload is served (the backend or a gateway), which asks the contract one
question before each response:

```rust
if !leases.is_valid(&resource_id, &buyer) {
    return Err(Denied);
}
```

The contract never holds funds and never stores the payload. It stores only the
grant itself, so it is cheap to write, cheap to read and trivial to audit.

Why ledger sequence numbers instead of timestamps: Soroban has no reliable
wall-clock source inside a contract. `env.ledger().sequence()` is monotonic and
agreed on by the network, so expiry is deterministic and cannot be manipulated
by a caller. At roughly 5 seconds per ledger, 17,280 ledgers is about one day.

Three design decisions shape this contract:

1. **The admin grants and revokes.** Buyers never write. A lease exists because
   the platform confirmed payment off-chain and then issued it.
2. **Expiry is exclusive.** A lease is valid while
   `expires_at > ledger.sequence()`. On the ledger whose sequence equals
   `expires_at` the lease is already expired. The same rule applies to
   `subscription`, so a single off-chain rule covers both.
3. **Every read is permissionless.** `is_valid`, `get_lease`, `lease_status` and
   `check_leases` need no signature, so gateways can verify access without a
   service account, and anyone can audit a buyer's entitlement.

## Repository scope

This repository is one of three independent contract repositories split out of
the original `contracts` monorepo, alongside
[`vault-registry`](https://github.com/Access-lease/vault-registry) and
[`subscription`](https://github.com/Access-lease/subscription).

There is **no cross-contract call** to `vault-registry`: the admin that grants
leases is the same backend wallet that registers resources, so existence of the
resource is trusted rather than re-checked on chain. This keeps the two
deployments and their upgrade paths independent. Consumers that need both facts
should read `vault-registry::exists(id)` as well. The full trust model is in
[`docs/CONTRACTS.md`](docs/CONTRACTS.md).

## Architecture

```
   admin (backend)
        | grant / extend / revoke
        v
  +-------------------+      is_valid / get_lease / lease_status
  |   AccessLease     | <--------------------------------- gateway, indexers
  |-------------------|                                   anyone
  | auth: admin       |
  | auth: pending     |      upgrade / migrate
  |       admin       | <--------------------------------- admin
  |-------------------|
  | instance:  Admin, PendingAdmin, Version              |
  | persistent: Lease(resource_id, buyer)                |
  +-------------------+-----------------------------------+
```

Layers inside `src/lib.rs`:

1. **Types**: `Lease`, `PendingAdminProposal`, `LeaseStatus`, `DataKey`,
   `Error` and the event structs. These are the storage and wire ABI.
2. **Admin lifecycle**: `init`, `set_admin`, `propose_admin`, `accept_admin`,
   `cancel_admin_proposal`, `pending_admin`, `pending_admin_proposal`.
3. **Lease lifecycle**: `grant_lease`, `grant_leases`, `extend_lease`,
   `revoke_lease`, `revoke_leases`.
4. **Reads**: `is_valid`, `get_lease`, `lease_status`, `check_leases`.
5. **Storage and TTL policy**: every write and relevant read extends the entry.

### Storage layout

| Key | Storage | Value | Notes |
|---|---|---|---|
| `DataKey::Admin` | instance | `Address` | Set by `init`; gates every write |
| `DataKey::PendingAdmin` | instance | `PendingAdminProposal` | Present only between propose and accept/cancel |
| `DataKey::Version` | instance | `String` | Written by `init`, refreshed by `migrate` |
| `DataKey::Lease(resource_id, buyer)` | persistent | `Lease` | One entry per grant; deleted on revoke |

The lease key is the `(resource_id, buyer)` pair, so a buyer holds at most one
lease per resource. Granting again while a lease is live returns
`AlreadyActive`; once it has expired, a new grant starts from the current ledger
and preserves the original `granted_at`.

### TTL policy

| Constant | Value | Purpose |
|---|---|---|
| `PERSISTENT_TTL` | 90 days | Retention window for lease entries |
| `PERSISTENT_TTL_THRESHOLD` | 89 days | Bump only when an entry is close to archival |
| `ADMIN_PROPOSAL_TTL_LEDGERS` | 30 days | Acceptance deadline for a pending admin |

Every entrypoint that touches a lease extends its TTL. `extend_instance_ttl()` is
a permissionless no-op bump for the instance entry, useful after long quiet
periods.

## Data model

```rust
pub struct Lease {
    pub resource_id: String,    // 1..=64 bytes
    pub buyer: Address,
    pub granted_at: u32,        // first grant ledger, preserved across re-grants
    pub expires_at: u32,        // exclusive boundary
    pub duration_ledgers: u32,  // originally requested duration, never rewritten
}

pub enum LeaseStatus {
    Missing,        // never granted, or revoked
    Active(u32),    // live; value is expires_at - ledger.sequence()
    Expired,        // record exists, expires_at <= ledger.sequence()
}

pub struct PendingAdminProposal {
    pub pending_admin: Address,
    pub deadline: u32,          // last ledger on which accept_admin works
}
```

| Constant | Value | Meaning |
|---|---|---|
| `MAX_RESOURCE_ID_LEN` | 64 | Longer ids return `InvalidResourceId` |
| `MAX_BATCH_SIZE` | 50 | Cap for `grant_leases`, `revoke_leases`, `check_leases` |
| `MAX_LEASE_DURATION` | `u32::MAX` | No policy cap; only the `u32` overflow guard applies |

## Access control

| Entrypoint | Required signer |
|---|---|
| `init(admin)` | none, callable once |
| `grant_lease`, `grant_leases`, `extend_lease`, `revoke_lease`, `revoke_leases` | admin |
| `set_admin`, `propose_admin`, `cancel_admin_proposal` | current admin |
| `accept_admin` | the nominated pending admin |
| `upgrade`, `migrate` | admin |
| `is_valid`, `get_lease`, `lease_status`, `check_leases`, `pending_admin`, `admin` | none |

Admin rotation is two-step. `propose_admin` stores a nominee plus a deadline,
`accept_admin` must be signed by the nominee before that deadline, and
`cancel_admin_proposal` withdraws it. A direct `set_admin` also clears any
outstanding proposal so it cannot be accepted afterwards.

## API reference

| Function | Returns | Errors |
|---|---|---|
| `init(admin)` | `()` | `AlreadyInitialised` |
| `admin()` | `Address` | `NotInitialised` |
| `set_admin(new_admin)` | `()` | `NotInitialised` |
| `propose_admin(pending_admin)` | `()` | `NotInitialised`, `AlreadyAdmin`, `AlreadyPendingAdmin` |
| `accept_admin(pending_admin)` | `()` | `NoPendingAdmin`, `NotPendingAdmin`, `AdminProposalExpired` |
| `cancel_admin_proposal()` | `()` | `NoPendingProposal` |
| `pending_admin()` | `Option<Address>` | none |
| `pending_admin_proposal()` | `Option<PendingAdminProposal>` | none |
| `grant_lease(resource_id, buyer, duration_ledgers)` | `Lease` | `NotInitialised`, `InvalidResourceId`, `InvalidDuration`, `AlreadyActive` |
| `grant_leases(requests)` | `Vec<Lease>` | `InvalidDuration` (empty), `BatchTooLarge`, plus any per-item error |
| `extend_lease(resource_id, buyer, extra_ledgers)` | `Lease` | `NotInitialised`, `LeaseNotFound`, `InvalidDuration` |
| `revoke_lease(resource_id, buyer)` | `()` | `NotInitialised`, `LeaseNotFound` |
| `revoke_leases(pairs)` | `()` | `InvalidDuration` (empty), `BatchTooLarge` |
| `is_valid(resource_id, buyer)` | `bool` | none |
| `get_lease(resource_id, buyer)` | `Lease` | `LeaseNotFound` |
| `lease_status(resource_id, buyer)` | `LeaseStatus` | none |
| `check_leases(queries)` | `Vec<LeaseStatus>` | `InvalidDuration` (empty), `BatchTooLarge` |
| `extend_instance_ttl()` | `()` | none |
| `get_version()` | `String` | none |
| `is_compatible()` | `bool` | none |
| `upgrade(new_wasm_hash)` | `()` | `NotInitialised` |
| `migrate()` | `()` | `NotInitialised` |

Batch entrypoints are index-aligned with their input: `result[i]` describes
`queries[i]`. A missing record is reported as `LeaseStatus::Missing`, not as an
error, so a mixed batch never fails as a whole.

`extend_lease` adds to `max(expires_at, ledger.sequence())`: an active lease
keeps its remaining time, an expired one restarts from now. `duration_ledgers`
always reports the duration of the original grant and is never rewritten.

## Events

| Topic | Emitted by | Data |
|---|---|---|
| `init` | `init` | `admin` |
| `setadmin` | `set_admin`, `accept_admin` | `new_admin` |
| `proposeadmin` | `propose_admin` | `pending_admin` |
| `acceptadmin` | `accept_admin` | `new_admin` |
| `canceladmin` | `cancel_admin_proposal` | `cancelled_pending_admin` |
| `grant` | `grant_lease`, `grant_leases` | `resource_id`, `buyer`, `expires_at` |
| `extend` | `extend_lease` | `resource_id`, `buyer`, `expires_at` |
| `revoke` | `revoke_lease`, `revoke_leases` | `resource_id`, `buyer` |
| `upgrade` | `upgrade` | `new_wasm_hash` |
| `migrate` | `migrate` | `version` |

## Error codes

| Code | Name | Meaning |
|---|---|---|
| 1 | `NotAdmin` | Reserved, never returned (auth traps instead) |
| 2 | `LeaseNotFound` | No lease for that pair |
| 3 | `AlreadyActive` | A live lease already exists |
| 4 | `InvalidDuration` | Zero duration, or empty batch |
| 5 | `NotInitialised` | `init` has not run |
| 7 | `AlreadyInitialised` | `init` already ran |
| 8 | `LeaseExpired` | Reserved for expired-lease paths |
| 9 | `InvalidResourceId` | Id empty or too long |
| 10 | `NoPendingAdmin` | No proposal to accept |
| 11 | `NotPendingAdmin` | Caller is not the nominee |
| 12 | `BatchTooLarge` | More than 50 entries |
| 13 | `NoPendingProposal` | No proposal to cancel |
| 14 | `AdminProposalExpired` | Deadline passed |
| 15 | `AlreadyAdmin` | Nominee is the current admin |
| 16 | `AlreadyPendingAdmin` | Nominee is already pending |

Codes are pinned by `error_codes_are_stable`. Numbering is per-contract:
`AlreadyInitialised` is `7` here, `8` in `vault-registry` and `9` in
`subscription`.

## Usage from Rust

```rust
use soroban_sdk::{Address, Env, String, vec};

let leases = AccessLeaseClient::new(&env, &lease_id);

// Issue a 30-day lease (admin only).
let resource = String::from_str(&env, "acme-corp/quarterly-report-2024");
let lease = leases.grant_lease(&resource, &buyer, &(30 * 17_280));

// Gateway check before serving the payload. No signature required.
if !leases.is_valid(&resource, &buyer) {
    // deny
}

// Distinguish missing, active and expired in one call.
match leases.lease_status(&resource, &buyer) {
    LeaseStatus::Active(remaining) => { /* remaining ledgers of access */ }
    LeaseStatus::Expired => { /* renew or deny */ }
    LeaseStatus::Missing => { /* never granted, or revoked */ }
}

// Filter many pairs in a single transaction (max 50).
let pairs = vec![
    &env,
    (resource.clone(), buyer.clone()),
    (resource.clone(), other_buyer.clone()),
];
let statuses = leases.check_leases(&pairs);
```

## Usage from the Stellar CLI

```bash
LEASES=<C_LEASE_ID>

# Grant 30 days of access (admin signs).
stellar contract invoke --id "$LEASES" --source-account "$ADMIN" --network testnet \
  -- grant_lease \
  --resource_id 'acme-corp/quarterly-report-2024' \
  --buyer "$BUYER_ADDRESS" \
  --duration_ledgers 518400

# Verify access. Reads are permissionless.
stellar contract invoke --id "$LEASES" --network testnet \
  -- is_valid \
  --resource_id 'acme-corp/quarterly-report-2024' \
  --buyer "$BUYER_ADDRESS"

# Rotate the admin through the two-step flow.
stellar contract invoke --id "$LEASES" --source-account "$ADMIN" --network testnet \
  -- propose_admin --pending_admin "$NEW_ADMIN"
stellar contract invoke --id "$LEASES" --source-account "$NEW_ADMIN" --network testnet \
  -- accept_admin --pending_admin "$NEW_ADMIN_ADDRESS"
```

## Repository layout

```
.
|-- src/
|   |-- lib.rs            types, admin lifecycle, lease lifecycle, reads
|   |-- expiry_props.rs   proptest properties for expiry and TTL arithmetic
|   `-- tests in lib.rs   auth, batching, events, XDR stability
|-- tests/contract_auth.rs  integration tests over the contract boundary
|-- common/               vendored shared crate: version + TTL helpers
|-- docs/CONTRACTS.md     interface, storage, events and error reference
|-- fixtures/             prebuilt WASM plus sha256 for the upgrade tests
|-- .github/workflows/    CI: fmt, clippy, tests, MSRV, audit, WASM build
|-- Cargo.toml            package + [workspace] members = ["common"]
|-- Makefile              build, test, fixture regeneration
`-- rust-toolchain.toml   pinned toolchain
```

`common` is vendored so this repository builds standalone. The same crate exists
in `vault-registry` and `subscription` and the three copies must stay identical.

## Build and test

```bash
cargo test --workspace
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings

stellar contract build
# -> target/wasm32v1-none/release/access_lease.wasm
```

The test suite mixes unit tests, proptest property tests for the expiry
arithmetic, integration tests behind `tests/`, and a golden XDR-length test that
pins the `Lease` encoding. That last one fails deliberately if a field is added,
removed or reordered; update `LEASE_XDR_LEN` only when the layout change is
intended, and treat the old entries as unreadable.

### Upgrade fixture

```bash
make fixture          # rebuild access_lease.wasm into fixtures/
make fixture-verify   # confirm fixtures/*.sha256 matches
```

The fixture must expose the lease entrypoints, because the upgrade tests call
`grant_lease`, `is_valid`, `admin` and `migrate` on the upgraded contract.

## Deploy and upgrade

```bash
stellar network add testnet \
  --rpc-url https://soroban-testnet.stellar.org \
  --network-passphrase "Test SDF Network ; September 2015"

ID=$(stellar contract deploy \
  --wasm target/wasm32v1-none/release/access_lease.wasm \
  --source-account deployer --network testnet)
stellar contract invoke --id "$ID" --source-account deployer --network testnet \
  -- init --admin "$PLATFORM_ADMIN"

HASH=$(stellar contract upload \
  --wasm target/wasm32v1-none/release/access_lease.wasm \
  --source-account deployer --network testnet)
stellar contract invoke --id "$ID" --source-account "$PLATFORM_ADMIN" --network testnet \
  -- upgrade --new_wasm_hash "$HASH"
stellar contract invoke --id "$ID" --source-account "$PLATFORM_ADMIN" --network testnet \
  -- migrate
```

Lease records are preserved across upgrades. If `Lease` or `DataKey` changes
shape, existing entries stop decoding, so ship a migration path in the new WASM
before calling `upgrade` in production.

## Related repositories

| Repo | Description |
|---|---|
| [`Access-lease/vault-registry`](https://github.com/Access-lease/vault-registry) | Resource catalogue: ownership, price, metadata, tags |
| [`Access-lease/subscription`](https://github.com/Access-lease/subscription) | Recurring 30-day subscription plans |

## License

MIT (c) 2025 Busiii-adetiba
