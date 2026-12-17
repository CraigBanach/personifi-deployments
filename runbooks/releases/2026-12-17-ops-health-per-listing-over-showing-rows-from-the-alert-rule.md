# One-off release: Ops health: per-listing over-showing rows from the alert rules

A separate copy of the rules flagged Cardmarket lag the alert ignores

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source cd460f90a2214cc16efa44196a6574206f53ae1b (archive SHA-256 4663278a0d8ced38ac5bb8ca24f95617503a8dabfb2ee226a66420fc53d00235); commits since the live backend:

- cd460f90 ops health: per-listing over-showing rows built from the alert's own pieces
- a3984e91 scripts: per-listing over-showing check with the shop alert's own rules
- 956cf2dc scripts: read-only check for the first new-core CardTrader Zero batch
- 720db412 test(cardmarket): a failed engine read queues no listing sync

## Exact-source validation

Home VM validation passed from 2026-12-17T18:48:42Z to 2026-12-17T19:02:58Z (14 min) with check plan proof=true, browser=full. Phases: install 56s, source 240s, proof-standard-a 406s, backend-scripts 424s, proof-standard-b 440s, proof-recovery 469s, local-stack 559s, proof-inventory 0s. Backend units: 5743 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261217T184801Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:fed8fc59beb27a0c69ecd3b08dda3bcd1f84e22bf748657eb03a41d2d9e4118a
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b9f7940d42dfff4fff617b6719727051fbe5877754fae9a2231c70992cce2c7a (ccf787f718b6dd690d7354a21530be8c8877f8be), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35 (f28b14482fa579d6207f0d3f8489792e833dca11). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T19:05:00Z; live verification pending.

## Verified completion

At 2026-12-17T19:09:46Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fed8fc59beb27a0c69ecd3b08dda3bcd1f84e22bf748657eb03a41d2d9e4118a, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T19:10:22Z three consecutive uncached checks confirmed the exact backend and storefront identities.
