# One-off release: CardTrader matcher maps Simplified Chinese cards to CS sets

SortSwift codes Chinese sets csv8c, csv10c, cs4bc; CardTrader uses csv8, csv10, cs4b with no language choice. 41 in-stock Chinese cards found no CardTrader set.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 78120c423751bec046afe3a6c375718f4596dd99 (archive SHA-256 07ef9bc589d4091e31cfad560932216a79a4071e641b8b5b38a1710303cc4227); commits since the live backend:

- 78120c42 fix: CardTrader matcher maps Simplified Chinese cards to CardTrader's CS sets

## Exact-source validation

Home VM validation passed from 2026-12-16T03:13:35Z to 2026-12-16T03:26:12Z (13 min) with check plan proof=true, browser=functional. Phases: install 51s, source 234s, proof-standard-a 406s, proof-standard-b 423s, backend-scripts 426s, proof-recovery 457s, local-stack 472s, proof-inventory 0s. Backend units: 5436 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T031255Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:1e469dbaaf924e2f3dfae946b1093072c9da3c678125c446e749a1a8020e942b
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c3105b7bd5a5777774e47c99b55e3f4a7f4058b609dc77569375dc9ffa577cb7 (28df4fdd56035d4f4c568097650e6d6180179525), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T03:28:27Z; live verification pending.

## Verified completion

At 2026-12-16T03:31:09Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1e469dbaaf924e2f3dfae946b1093072c9da3c678125c446e749a1a8020e942b, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T03:31:46Z three consecutive uncached checks confirmed the exact backend and storefront identities.
