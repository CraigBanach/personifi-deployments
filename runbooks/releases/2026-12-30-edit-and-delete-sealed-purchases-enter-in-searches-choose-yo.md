# One-off release: Edit and delete sealed purchases, Enter in searches, choose-your-card listings, category pages

Owner requests of 30 Dec, plus third-level category pages showing as not found.

Owner approval: "Owner, 30 Dec 2026: 'Also, I need you to spec out & then implement being able to edit/delete a sealed purchase.'; 'Also, throughout, I want the search products etc. inputs to submit/select when hitting enter.'; 'Yes' to building the choose-your-card eBay listings, Pitch Black first; 'Re-instate the 15 minute loop, reaching out to other sessions to keep them moving & orchestrating releases'. Also contains another session's fix for category pages showing as not found (ac993ed1), which the owner has been told about but has not separately approved. Contains two database migrations; automatic rollback is off.". Exact main source bd0a0daf736241be1d07296acff606ec674d2c17 (archive SHA-256 b6fdfcf7bd21acdd5bb10d894ab122e16a72635717775319e242dcdaa9f5c48c); commits since the live backend:

- bd0a0daf fix(purchasing): list the sealed purchase change guard with the reviewed guards
- ac993ed1 fix(shop): category pages three levels down open again
- 2fb5bf4b feat(ebay): "choose your card" listings, one for a whole set
- 741b2d1f feat(admin): edit and delete sealed purchases; Enter runs product searches

## Exact-source validation

Home VM validation passed from 2026-12-30T14:55:17Z to 2026-12-30T15:10:13Z (15 min) with check plan proof=true, browser=full. Phases: install 54s, source 254s, proof-standard-a 405s, proof-recovery 424s, backend-scripts 435s, proof-standard-b 444s, local-stack 588s, proof-inventory 0s. Backend units: 5911 passed, 0 failed. Browser results: stateful 42, readonly 112, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261230T145435Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:46a9e9784b8489d689a0195d4a1d89f63e47158f6b54cd6e161c5ffec8281e10
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:ceb42709fa9956021bf55ea1c3591e712c97da4e71b624a2ea965a1636b0c1cd

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:dd5beaad0f5e0427fd145be598737f25bdf4b882f371385e3c34c89ad53d1d71 (7a89a6fbca67e855637488b01e15571e95dea750), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:e9efb169adf617f5d4fe25c792ae7362d3e8ad828eb1d3fd0c90b16df31bb2c0 (7a89a6fbca67e855637488b01e15571e95dea750). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261230150000EbayCardSets.ts, apps/backend/src/modules/purchasing/migrations/Migration20261230160000SealedPurchaseChanges.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-30T15:13:38Z; live verification pending.

## Verified completion

At 2026-12-30T15:16:46Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:46a9e9784b8489d689a0195d4a1d89f63e47158f6b54cd6e161c5ffec8281e10, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:ceb42709fa9956021bf55ea1c3591e712c97da4e71b624a2ea965a1636b0c1cd, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-30T15:17:14Z three consecutive uncached checks confirmed the exact backend and storefront identities.
