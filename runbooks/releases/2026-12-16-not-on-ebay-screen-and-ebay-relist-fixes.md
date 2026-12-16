# One-off release: Not on eBay screen and eBay relist fixes

Adds Channels -> eBay -> Not on eBay (every in-stock product with no live listing, and why), lets the daily plan take products whose earlier attempts made no listing, and lets the owner relist old-publisher listings that expired at migration.

Owner approval: "I'm going to bed, work this out & get this deployed if it's ready (owner, 15 Dec 2026)". Exact main source ff3c92ae0538b991a61217cd4f566aa48970395f (archive SHA-256 6abcefd67f3f996591475c1febf2bb4561a1e782a9884fe4392b0187e152427c); commits since the live backend:

- ff3c92ae feat: Not on eBay screen with reasons; the daily plan takes products whose earlier attempts made no listing; expired old-publisher listings can be relisted

## Exact-source validation

Home VM validation passed from 2026-12-16T00:37:55Z to 2026-12-16T00:57:24Z (19 min) with check plan proof=true, browser=functional. Phases: install 59s, source 646s, proof-standard-a 395s, proof-standard-b 415s, backend-scripts 418s, proof-recovery 452s, local-stack 462s, proof-inventory 0s. Backend units: 5433 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T003713Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:bd7ad780b00120583788517ba9a91db5e4fa98861d1245ef9b90b3b658df1df7
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:dd6bc8b4be797726e0bc5f90fba6ff4a7ab81ba51ff977aee96d68fee2a38e54 (1bf1be5259ff4b4093b977ca4590ac1b882dfcff), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T00:59:23Z; live verification pending.

## Verified completion

At 2026-12-16T01:02:06Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:bd7ad780b00120583788517ba9a91db5e4fa98861d1245ef9b90b3b658df1df7, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T01:02:42Z three consecutive uncached checks confirmed the exact backend and storefront identities.
