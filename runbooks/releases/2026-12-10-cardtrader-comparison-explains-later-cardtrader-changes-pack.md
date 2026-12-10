# One-off release: CardTrader comparison explains later CardTrader changes; Pack and Click & Drop leave cancelled lines out

CardTrader orders switch readiness: #186 explained; missing cards not packed or declared

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source ef0ec64b36ce8cbd3612e1e292bc9299a8b61728 (archive SHA-256 01e8ed8da9cc2662d0346b694cad59c5a46a402a74f1aec53bac9d145250f24a); commits since the live backend:

- ef0ec64b fix: Click & Drop leaves lines the marketplace cancelled out of the parcel
- e7185c35 feat: Pack marks lines the marketplace cancelled to leave out of the parcel
- e42bee92 feat: CardTrader order comparison explains differences from later CardTrader changes

## Exact-source validation

Home VM validation passed from 2026-12-10T01:25:28Z to 2026-12-10T01:51:59Z (27 min) with check plan proof=true, browser=functional. Phases: install 48s, source 398s, local-stack 498s, backend-scripts 284s, proof-standard-a 279s, proof-standard-b 264s, proof-recovery 312s, proof-inventory 1s. Backend units: 5411 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261210T012449Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:7b6974c3375cd602d77d66b521f45f8115f262d3a99bfa7ad673b1cb82ec9cbf
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:445f6cb7d7c9a4ff2c7b651233f41674e63f48fa6ff00a8d8b4672561f2f2439 (3826c699fdf97794b04def8f3c22ceed8d664d87), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-10T01:57:50Z; live verification pending.

## Verified completion

At 2026-12-10T01:59:46Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7b6974c3375cd602d77d66b521f45f8115f262d3a99bfa7ad673b1cb82ec9cbf, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-10T02:00:10Z three consecutive uncached checks confirmed the exact backend and storefront identities.
