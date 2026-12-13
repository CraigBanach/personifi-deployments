# One-off release: Remove the old Cardmarket order intake (phase 6)

Cardmarket orders run on the new core since 8 Dec and the last old-code order, #256, settled at 20:10 on 13 Dec; no old-code attached order is open on any channel. This removes the old Cardmarket order intake job, original intake, release and financial-source adapters (708 lines). Full unit suite and typecheck green on the home server.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source d5aef57359e5c9ba483e9f80900b2810f2a8a9ba (archive SHA-256 a53d485466838f0154bc8389715303b75d4e46fdf36111ff29349b9bbaad1ca0); commits since the live backend:

- d5aef573 docs: Cardmarket order intake removed; CardTrader removal waits for its first new-core order
- 21243136 refactor: remove the old Cardmarket order intake (phase 6)

## Exact-source validation

Home VM validation passed from 2026-12-13T20:16:40Z to 2026-12-13T20:29:16Z (13 min) with check plan proof=true, browser=functional. Phases: install 51s, source 229s, proof-standard-a 397s, proof-standard-b 415s, backend-scripts 439s, proof-recovery 454s, local-stack 474s, proof-inventory 0s. Backend units: 5393 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261213T201600Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:3fdef9cc051f259bf6975803ee0e9536d81165b7b7787023a9b4c6724978f6df
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9b5b642437f5ced29ed85a8d5e2750cb98ff4d740d20ece8c8cbfffc11ef2f34 (9fa6dd6b4d5df9b638aacba73148072b2720573c), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-13T20:31:12Z; live verification pending.

## Verified completion

At 2026-12-13T20:33:32Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3fdef9cc051f259bf6975803ee0e9536d81165b7b7787023a9b4c6724978f6df, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-13T20:33:59Z three consecutive uncached checks confirmed the exact backend and storefront identities.
