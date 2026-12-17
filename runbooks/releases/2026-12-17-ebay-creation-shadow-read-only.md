# One-off release: eBay creation shadow (read-only)

Compare old lifecycle create requests with the new core before moving creations

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 037b81b4754072fff589279a13db69e62811a8c5 (archive SHA-256 91f55249c1117568366b623241a5974f7ab08b885fe1c733e2490ff9a9e8f3be); commits since the live backend:

- 037b81b4 eBay creation shadow: compare the old lifecycle's create requests with the new core's
- 4eec33d0 docs: shop category and Best Offer are already in the eBay payload builder
- 3d123256 docs: eBay execution plan: relists ride on creations; creation reuses pure builders

## Exact-source validation

Home VM validation passed from 2026-12-17T08:49:14Z to 2026-12-17T09:03:30Z (14 min) with check plan proof=true, browser=functional. Phases: install 52s, source 270s, proof-standard-a 448s, backend-scripts 454s, proof-standard-b 477s, proof-recovery 517s, local-stack 533s, proof-inventory 0s. Backend units: 5730 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T084833Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:38e59cf4b9eafabc4360ad80549e3fce3c27b650cc82c29a6f1c203c30f54c13
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:07c6da138915544242f9df0d85881d739c2f1179193cbb349886727e83c5388a (41d686264711cad81ab5d3e43557fbc3be49c765), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T09:05:27Z; live verification pending.

## Verified completion

At 2026-12-17T09:08:24Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:38e59cf4b9eafabc4360ad80549e3fce3c27b650cc82c29a6f1c203c30f54c13, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T09:08:46Z three consecutive uncached checks confirmed the exact backend and storefront identities.
