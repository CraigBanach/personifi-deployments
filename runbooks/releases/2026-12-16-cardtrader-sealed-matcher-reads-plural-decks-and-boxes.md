# One-off release: CardTrader sealed matcher reads plural decks and boxes

The 399.99 GBP Marvel Super Heroes Collector Edition Commander deck set went unmatched on CardTrader because its name says Decks.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 0a085e43cdee993be46ea56b29ffa70680993c03 (archive SHA-256 f79b158d91585512fa0eacff7a5d6e9c42d4394461e35f3963a2e24ef0bd5026); commits since the live backend:

- 0a085e43 fix: CardTrader sealed matcher reads plural decks and boxes as singular

## Exact-source validation

Home VM validation passed from 2026-12-16T03:59:52Z to 2026-12-16T04:12:09Z (12 min) with check plan proof=true, browser=functional. Phases: install 47s, source 225s, proof-standard-a 401s, proof-standard-b 418s, backend-scripts 424s, proof-recovery 452s, local-stack 465s, proof-inventory 0s. Backend units: 5438 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T035912Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:08d4e5fcca58e88188723d2d4c3bf2024f0046ac4c13b30e6c42d911bd64dc63
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:5a0070b168b1303cefa69a7047722da7ab6443095e27a8200f18a39c359b7571 (d20ff6f5224f0fad1d6f773f5cbed601f1178ded), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T04:14:09Z; live verification pending.

## Verified completion

At 2026-12-16T04:16:35Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:08d4e5fcca58e88188723d2d4c3bf2024f0046ac4c13b30e6c42d911bd64dc63, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T04:16:57Z three consecutive uncached checks confirmed the exact backend and storefront identities.
