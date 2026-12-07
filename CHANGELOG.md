# Changelog

All notable changes to the SynapsVault contracts are documented here.

This file tracks **public-interface changes** (new / removed / renamed
entrypoints, changed argument types or return types), **storage-layout
changes** (new or removed `DataKey` variants, changed struct fields), and
**error-code changes** (new codes, renumbered codes, codes that change
meaning).  Internal refactors that do not affect the on-chain interface are
omitted.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versions follow [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`):
- **MAJOR** — breaking change (storage layout, removed entrypoint, renumbered
  error code, changed event shape).
- **MINOR** — backwards-compatible addition (new entrypoint, new event, new
  error code with a previously-unused discriminant).
- **PATCH** — bug fix or internal refactor with no observable interface change.

> **Note for maintainers:** every pull request that changes a contract's public
> interface, storage layout, events, or error codes **must** add an entry here
> and update `docs/CONTRACTS.md` in the same PR.  The CI `check-events` job
> enforces that `docs/CONTRACTS.md` event tables stay in sync with the source.

---

## [Unreleased]

### access-lease

#### Added
- `propose_admin(pending_admin)` — step 1 of the new two-step admin rotation
  flow (issue #42).  The current admin nominates a new address.  Stores a
  `PendingAdmin` entry in instance storage.  Emits `("proposeadmin",)`.
- `accept_admin(pending_admin)` — step 2.  The nominated address accepts,
  becomes the new admin, and the pending-admin slot is cleared.  Emits
  `("acceptadmin",)` followed by the canonical `("setadmin",)`.
- `pending_admin()` — read-only view of the currently nominated address, or
  `None` if no proposal is outstanding.
- `DataKey::PendingAdmin` — new instance-storage key for the pending address.
- `Error::NoPendingAdmin` (code 10) — `accept_admin` called with no pending
  proposal.
- `Error::NotPendingAdmin` (code 11) — `accept_admin` called by an address
  that is not the nominated pending admin.
- `("proposeadmin",)` and `("acceptadmin",)` events added to the Events table
  in `docs/CONTRACTS.md`.

#### Changed
- `set_admin` is now **deprecated** in favour of the two-step flow.  It
  remains callable for backwards compatibility but also clears any outstanding
  pending-admin proposal.

## [0.1.0] — 2025-01-01

### access-lease — 0.1.0

#### Added
- `init(admin)`, `admin()`, `set_admin(new_admin)`.
- `grant_lease(resource_id, buyer, duration_ledgers)` /
  `grant_leases(requests)` — single and batch lease grant.
- `extend_lease(resource_id, buyer, extra_ledgers)`.
- `revoke_lease(resource_id, buyer)`.
- `is_valid(resource_id, buyer)` / `get_lease(resource_id, buyer)`.
- `upgrade(new_wasm_hash)` / `migrate()` / `get_version()` /
  `is_compatible()` / `get_version()`.

**Storage keys:** `Admin`, `Version`, `Lease(resource_id, buyer)`.

**Events:** `init`, `setadmin`, `grant`, `extend`, `revoke`, `upgrade`,
`migrate`.

**Errors:**

| Code | Name |
|---|---|
| 1 | `NotAdmin` (reserved) |
| 2 | `LeaseNotFound` |
| 3 | `AlreadyActive` |
| 4 | `InvalidDuration` |
| 5 | `NotInitialised` |
| 7 | `AlreadyInitialised` |
| 8 | `LeaseExpired` (reserved) |
| 9 | `InvalidResourceId` |

---

