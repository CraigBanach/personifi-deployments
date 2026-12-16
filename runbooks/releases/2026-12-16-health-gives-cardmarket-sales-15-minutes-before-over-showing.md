# One-off release: Health gives Cardmarket sales 15 minutes before over-showing

A Cardmarket reservation read as over-showing before its ten-minute cycle sent it.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source db941ce1bc6e388ce9890aa7cbae5475cece543b (archive SHA-256 ab176a47f1337e5b588d108b488bf71ddeca65360406bf96c674d4e05f3b3c34); commits since the live backend:

- db941ce1 fix(health): a Cardmarket sale gets 15 minutes before it counts as over-showing
- 2c5fc160 test(storefront): gallery shows the foil effect on the first image only
- 2a1aa184 fix(intake): correct 11 scan listing titles that repeat the card number
- a2e6449e feat(storefront): foil effect on the first photo only, with its switch on foil product pages
- 9233c201 feat(intake): find each card's scan when Remarks names only the scanning run
- 65bc2f74 feat(cardmarket): the home worker puts the owner's scans on articles; Unlimited is the ordinary printing
- 17d3b30c feat: collection offer job makes a Google Sheet from the buying template

## Exact-source validation

Home VM validation passed from 2026-12-16T18:06:44Z to 2026-12-16T18:20:44Z (14 min) with check plan proof=true, browser=full. Phases: install 50s, source 237s, backend-scripts 404s, proof-standard-a 410s, proof-standard-b 434s, proof-recovery 461s, local-stack 551s, proof-inventory 0s. Backend units: 5503 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261216T180604Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:9026b9109e7dd6acd17a664b5a7a4a04287fd487f564da7b66255dc0df82b99b
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:da02acc5560bc675ec1206b0d0741c980e7817e10bad6c40a30d219dd08edfa9

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:0f0ffb11d3c5dd6a48cf5b0e62f2328287164d792541fbfc409e1d405508c975 (3140a24d5e873acfdad14718d43c8e857272ce1a), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:1d2c19acdced1ffa797bdeb9473e749acf6e5db2e5dff56bfd507f6a79ced05d (54c97ad3fd8f2a6bffec45bc5f64a46e9964516f). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261216220000CardmarketPhotoJobs.ts, apps/backend/src/modules/sort-swift-intake/migrations/Migration20261216230000IntakeScanTitles.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T18:23:45Z; live verification pending.

## Release agent outcome

At 2026-12-16T18:25:10Z the box's release agent reported failed: deploy-release.sh failed; this release ran migrations, so it was NOT rolled back: the new release is up and the Cardmarket worker stays drained (Cardmarket worker drained).
