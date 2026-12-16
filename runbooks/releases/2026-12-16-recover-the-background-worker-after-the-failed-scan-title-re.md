# One-off release: Recover the background worker after the failed scan-title release

The 18:23 release failed on a migration and left the worker down; this carries the migration fix and drain takeover.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source e50670afc710a4ceba15312a613452b9bff16984 (archive SHA-256 b0874b51cae5f2c1d54f832305f46aa3a1a235eab0dbe2c67abc1ab7469c824e); commits since the live backend:

- e50670af docs(collection-offers): use the midpoint for English Magic singles too
- 6dd09581 docs(collection-offers): restore paragraph break in pricing section
- 82801d33 docs(collection-offers): price singles at the eBay UK sold and Cardmarket UK midpoint
- 45255eb1 feat(todo): one urgent item when the background worker stops
- 751edeff fix(cardmarket): a release may take over a worker drain left for 45 minutes
- 4c5ac7f2 fix(intake): scan-title migration exports only its class
- ff26615e feat(mage): choose which sales channel's stock Mage sells, and say when it has no cards
- db941ce1 fix(health): a Cardmarket sale gets 15 minutes before it counts as over-showing
- 2c5fc160 test(storefront): gallery shows the foil effect on the first image only
- 2a1aa184 fix(intake): correct 11 scan listing titles that repeat the card number
- a2e6449e feat(storefront): foil effect on the first photo only, with its switch on foil product pages
- 9233c201 feat(intake): find each card's scan when Remarks names only the scanning run
- 65bc2f74 feat(cardmarket): the home worker puts the owner's scans on articles; Unlimited is the ordinary printing
- 17d3b30c feat: collection offer job makes a Google Sheet from the buying template

## Exact-source validation

Home VM validation passed from 2026-12-16T21:03:10Z to 2026-12-16T21:17:15Z (14 min) with check plan proof=true, browser=full. Phases: install 56s, source 239s, backend-scripts 399s, proof-standard-a 407s, proof-standard-b 435s, proof-recovery 460s, local-stack 549s, proof-inventory 0s. Backend units: 5505 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261216T210231Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:2da2c244ffaae2d92fd0cec2bcc4f621a97172cf3276f6c8a1d746354fc3a122
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:0f0ffb11d3c5dd6a48cf5b0e62f2328287164d792541fbfc409e1d405508c975 (3140a24d5e873acfdad14718d43c8e857272ce1a), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:1d2c19acdced1ffa797bdeb9473e749acf6e5db2e5dff56bfd507f6a79ced05d (54c97ad3fd8f2a6bffec45bc5f64a46e9964516f). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261216220000CardmarketPhotoJobs.ts, apps/backend/src/modules/sort-swift-intake/migrations/Migration20261216230000IntakeScanTitles.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T21:19:26Z; live verification pending.

## Verified completion

At 2026-12-16T21:21:47Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:2da2c244ffaae2d92fd0cec2bcc4f621a97172cf3276f6c8a1d746354fc3a122, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T21:22:15Z three consecutive uncached checks confirmed the exact backend and storefront identities.
