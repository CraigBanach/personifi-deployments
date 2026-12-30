# One-off release: eBay auction test groups, and a Sell it to us link on Pokémon singles

Nightly eBay auctions can be split at random between test groups with different starting prices, with a monthly loss limit; every group starts switched off. Cards with their own eBay listing and a copy to spare can be auctioned without touching that listing. Pokémon singles pages gain a link to sell us the card.

Owner approval: "Owner, 29 Dec 2026: asked 'Can finished work go live overnight without asking you?' (the 'offer to buy the visitor's card' box named as the first), answered 'Yes'; and 'build it in the order it gives' for the eBay auction test brief". Exact main source 4437fb952dc0dec9c6984deabc55e00e5ecf977a (archive SHA-256 34c3835051b9906e4f930916475116a48da92b88a3a7bd6dd715a5ee2625f88d); commits since the live backend:

- 4437fb95 feat(ebay): auction cards that have their own listing and a copy to spare
- 5ad365bd feat(ebay): auction test groups, a random draw and a monthly loss limit
- f2af7da0 feat(storefront): offer to buy the visitor's card on Pokémon singles pages

## Exact-source validation

Home VM validation passed from 2026-12-29T23:56:47Z to 2026-12-30T00:11:15Z (14 min) with check plan proof=true, browser=full. Phases: install 53s, source 248s, proof-standard-a 410s, backend-scripts 426s, proof-recovery 427s, proof-standard-b 443s, local-stack 567s, proof-inventory 0s. Backend units: 5819 passed, 0 failed. Browser results: stateful 39, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261229T235601Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c33f25b62b2531a466830d806098bc875e8a59b2b166495b2e4e4d3cfbf520a2
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:6b7a204e0bf5bf46999525a4df4ecdc79e339e2871b0c61610ebb5b88dd48812

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:8d47fd907eefa29022945ce6c8885bbd37159096bea4f019e61e7369b4337627 (184baabe700da2e236855f64316df14799af6011), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (cc3ec72a0b652fd12c979038f6caa2df9e0a8c6e). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261230013000EbayAuctionGroups.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-30T00:14:56Z; live verification pending.

## Verified completion

At 2026-12-30T00:17:50Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c33f25b62b2531a466830d806098bc875e8a59b2b166495b2e4e4d3cfbf520a2, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:6b7a204e0bf5bf46999525a4df4ecdc79e339e2871b0c61610ebb5b88dd48812, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-30T00:18:14Z three consecutive uncached checks confirmed the exact backend and storefront identities.
