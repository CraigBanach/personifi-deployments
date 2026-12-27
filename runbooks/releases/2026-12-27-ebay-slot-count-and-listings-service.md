# One-off release: eBay slot count and listings service

Ended eBay listings were counted as renewed (1,573 slots counted, eBay used 807). EbayListingsService now owns listing state; migration corrects existing end times.

Owner approval: "Get it live once validation is complete if it looks good (owner, 27 Dec)". Exact main source 6a79d88dd7fb6f93521c610e12b4ef3810a2af8d (archive SHA-256 a3c845f3924c7662906f115516473ea133cdd3d26870ec80402b4e827703317d); commits since the live backend:

- 6a79d88d fix(ebay): one service owns eBay listing state; stop counting ended listings as renewed

## Exact-source validation

Home VM validation passed from 2026-12-27T11:27:26Z to 2026-12-27T11:40:36Z (13 min) with check plan proof=true, browser=functional. Phases: install 56s, source 247s, proof-standard-a 398s, proof-recovery 416s, backend-scripts 433s, proof-standard-b 436s, local-stack 486s, proof-inventory 0s. Backend units: 5732 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261227T112643Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:56c68b27fb6b47c494f1b77a30221a956fa22d84727f307179af9894108f9eac
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1a3aa9936c6a445b28981487d89b416c01ba92dd6abb15b1d5deb8de86cd57b8 (cfdd2d7fad26664775208c5f71cd8a84b1e85c15), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (cc3ec72a0b652fd12c979038f6caa2df9e0a8c6e). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261227104310EbayEndedListingTimes.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-27T11:42:57Z; live verification pending.

## Verified completion

At 2026-12-27T11:45:43Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:56c68b27fb6b47c494f1b77a30221a956fa22d84727f307179af9894108f9eac, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-27T11:46:16Z three consecutive uncached checks confirmed the exact backend and storefront identities.
