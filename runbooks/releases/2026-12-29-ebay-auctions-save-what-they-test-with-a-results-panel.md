# One-off release: eBay auctions save what they test, with a results panel

Each auction now keeps its shop price, card cost and card details from when it was queued, so starting prices can be compared later. Adds nullable columns to one table; the daily batch picks the same cards at the same prices.

Owner approval: "Release part 1 first (saving the test details on each auction, plus the results panel), so January's auctions count.". Exact main source 184baabe700da2e236855f64316df14799af6011 (archive SHA-256 dcce663d10346ac3e4d06a87fad14b663a480b06886f5cd300f5e793bcbd24bd); commits since the live backend:

- 184baabe feat(ebay): auctions save what they test, with a results panel

## Exact-source validation

Home VM validation passed from 2026-12-29T23:36:26Z to 2026-12-29T23:49:29Z (13 min) with check plan proof=true, browser=functional. Phases: install 55s, source 250s, proof-standard-a 387s, proof-recovery 409s, backend-scripts 420s, proof-standard-b 424s, local-stack 476s, proof-inventory 0s. Backend units: 5808 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261229T233544Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:8d47fd907eefa29022945ce6c8885bbd37159096bea4f019e61e7369b4337627
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:372b6f5a9f0ba17ba72185ebae9dcaa8a2178355a1ec8dd751f5d4df2badc3b1 (c8cdb7046f414a87acefda29e38de842ef9f663e), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (cc3ec72a0b652fd12c979038f6caa2df9e0a8c6e). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261230003000EbayAuctionTestDetails.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-29T23:51:21Z; live verification pending.

## Verified completion

At 2026-12-29T23:53:21Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:8d47fd907eefa29022945ce6c8885bbd37159096bea4f019e61e7369b4337627, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-29T23:53:38Z three consecutive uncached checks confirmed the exact backend and storefront identities.
