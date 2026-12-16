# One-off release: Fix scan-title migration so the release completes

The scan-title migration exported data before its class; the 18:23 release failed and left the worker down.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 4c5ac7f20f12660f329c0f0e695fb9f7874f6369 (archive SHA-256 b83f8f6c147cc392dfb6b55e739106f2f45186a597facc28fcf5d5c08f50e60f); commits since the live backend:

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

Home VM validation passed from 2026-12-16T18:41:54Z to 2026-12-16T18:55:46Z (14 min) with check plan proof=true, browser=full. Phases: install 49s, source 237s, backend-scripts 393s, proof-standard-a 405s, proof-standard-b 426s, proof-recovery 456s, local-stack 545s, proof-inventory 0s. Backend units: 5503 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261216T184115Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:731c40598d927fe6ac9e11d7b386a9aeddef30505c7035c1d4d2484f24c260de
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:38e0b84cde4c2dda79ce0825e51f7f6488e226edfaf91e0183708069a1a75401

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:0f0ffb11d3c5dd6a48cf5b0e62f2328287164d792541fbfc409e1d405508c975 (3140a24d5e873acfdad14718d43c8e857272ce1a), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:1d2c19acdced1ffa797bdeb9473e749acf6e5db2e5dff56bfd507f6a79ced05d (54c97ad3fd8f2a6bffec45bc5f64a46e9964516f). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261216220000CardmarketPhotoJobs.ts, apps/backend/src/modules/sort-swift-intake/migrations/Migration20261216230000IntakeScanTitles.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T18:57:55Z; live verification pending.

## Release agent outcome

At 2026-12-16T19:14:09Z the box's release agent reported failed: worker did not drain within 15 minutes; nothing deployed (Cardmarket worker resume needs review).
