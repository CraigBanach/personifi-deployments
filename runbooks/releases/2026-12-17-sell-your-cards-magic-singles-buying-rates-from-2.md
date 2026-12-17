# One-off release: Sell your cards: Magic singles buying rates from £2

Owner approved the new Magic buying rates on the website (17 Dec)

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source f28b14482fa579d6207f0d3f8489792e833dca11 (archive SHA-256 e73d72e567190074c25435983877fb97ebf9a11916eb1042c6da0b0ed23095ef); commits since the live backend:

- f28b1448 Collection buying: lower of eBay and Cardmarket, Magic singles 60/75/80 from £2

## Exact-source validation

Home VM validation passed from 2026-12-17T17:17:34Z to 2026-12-17T17:29:18Z (12 min) with check plan proof=false, browser=full. Phases: install 51s, source 238s, backend-scripts 283s, local-stack 415s. Backend units: 5740 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Not required by the change plan

Not run, by the change plan: multichannel stock proof (no backend runtime change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T171653Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:45a30d99e6ce0ef21a15cc4b549a23260f2af8b7438d533aaf8a13acfe62fcf3 (unchanged)
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:45a30d99e6ce0ef21a15cc4b549a23260f2af8b7438d533aaf8a13acfe62fcf3 (1674474551409044b5d0f0584f3f53fcd43d8499), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:55dcf2e3027c1fdf6251889ad767d69fa9cd69dd87c62ecfa3d3b94436ca5dab (69a6db61887b84ddad567299d523e1794e0e86bd). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T17:30:39Z; live verification pending.

## Verified completion

At 2026-12-17T17:32:20Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:45a30d99e6ce0ef21a15cc4b549a23260f2af8b7438d533aaf8a13acfe62fcf3, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T17:32:57Z three consecutive uncached checks confirmed the exact backend and storefront identities.
