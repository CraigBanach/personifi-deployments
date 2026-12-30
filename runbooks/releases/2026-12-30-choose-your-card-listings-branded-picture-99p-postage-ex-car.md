# One-off release: Choose-your-card listings: branded picture, 99p postage, ex cards and tokens

Banner and own postage for set listings, and listings of ex cards and Magic tokens across sets, needed before listing the remaining sets

Owner approval: "Owner, 30 Dec 2026, in chat: 'Yes to the posting change for this. You can create a new postage policy that's pretty much the same as my other ones.' and 'Also, go ahead and create a variation listing for all different variants now.' Loop set by the owner covers orchestrating releases.". Exact main source 4c6c2f0b8c6ce473537803c62feec9b7563d1ef1 (archive SHA-256 e3525f8efdec679c09484237b3173e8659fd3789ed3ca7dda54a0b6fc3f681c8); commits since the live backend:

- 4c6c2f0b feat(ebay): choose-your-card listings for ex cards and Magic tokens across sets
- b779689a docs: where the set postage setting is
- 7979f62f feat(ebay): choose-your-card listings can have their own postage; plain foil on the reverse holo
- 48c03300 feat(ebay): set logos from a second source, for sets such as 30th Celebration
- 88a9cac3 feat(ebay): branded main picture for choose-your-card listings, with the offer the owner types

## Exact-source validation

Home VM validation passed from 2026-12-30T17:02:05Z to 2026-12-30T17:15:47Z (14 min) with check plan proof=true, browser=functional. Phases: install 61s, source 264s, proof-standard-a 388s, proof-recovery 407s, proof-standard-b 422s, backend-scripts 434s, local-stack 495s, proof-inventory 1s. Backend units: 5922 passed, 0 failed. Browser results: stateful 42, readonly 53, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261230T170125Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:82fe6721070075751f1debcf22a9d65037e7f92addca564667b31e0916d3d8e9
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:ceb42709fa9956021bf55ea1c3591e712c97da4e71b624a2ea965a1636b0c1cd (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:46a9e9784b8489d689a0195d4a1d89f63e47158f6b54cd6e161c5ffec8281e10 (bd0a0daf736241be1d07296acff606ec674d2c17), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:ceb42709fa9956021bf55ea1c3591e712c97da4e71b624a2ea965a1636b0c1cd (bd0a0daf736241be1d07296acff606ec674d2c17). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261230190000EbaySetCovers.ts, apps/backend/src/modules/channel-sync/migrations/Migration20261230202000EbaySetPostage.ts, apps/backend/src/modules/ebay/migrations/Migration20261230201000SetListingPostage.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-30T17:18:41Z; live verification pending.

## Verified completion

At 2026-12-30T17:20:58Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:82fe6721070075751f1debcf22a9d65037e7f92addca564667b31e0916d3d8e9, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:ceb42709fa9956021bf55ea1c3591e712c97da4e71b624a2ea965a1636b0c1cd, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-30T17:21:38Z three consecutive uncached checks confirmed the exact backend and storefront identities.
