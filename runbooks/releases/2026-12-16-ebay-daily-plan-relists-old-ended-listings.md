# One-off release: eBay daily plan relists old ended listings

The daily eBay plan now ranks old-publisher listings that ended unadopted (Final Fantasy decks, Marvel Jumpstart box) and the creation run replaces the ended listing when one wins a slot.

Owner approval: "Change that, I want the daily lister to list them (owner, 16 Dec 2026)". Exact main source 4fe2a6a9516e2cec6c299540f8538a2153f637b7 (archive SHA-256 c7967ede7f3f83d44015c0993aa9b785258611aadc72253fa806308fe2558437); commits since the live backend:

- 4fe2a6a9 feat: the eBay daily plan relists old-publisher listings that ended

## Exact-source validation

Home VM validation passed from 2026-12-16T10:26:41Z to 2026-12-16T10:39:03Z (12 min) with check plan proof=true, browser=functional. Phases: install 49s, source 228s, proof-standard-a 398s, backend-scripts 416s, proof-standard-b 417s, proof-recovery 451s, local-stack 463s, proof-inventory 0s. Backend units: 5448 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T102602Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:9c2f78ae64138cb9f988eb4597b393d9cc45f56efa60f0a0625607274bad0d8f
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:dc03d9af4c9cf2e8dfc3d498aa354cde515ad475bdb49e33c245a84d9e60d5e6 (002bf1424da58ea73c0ba599955ca591e9f33873), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T10:41:06Z; live verification pending.

## Verified completion

At 2026-12-16T10:43:31Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9c2f78ae64138cb9f988eb4597b393d9cc45f56efa60f0a0625607274bad0d8f, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T10:43:56Z three consecutive uncached checks confirmed the exact backend and storefront identities.
