# One-off release: List stock next on eBay; Today going live; settings products and prices; order switch verdict by orders compared; dead old code removed

Phase 5 screens; switch readiness; phase 6 prep (re-run after the worker proof named a removed spec)

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 9e6b8b64821200b580af5767e214930106035254 (archive SHA-256 6b5c43e647248924c2a80c080cfce5200eb9b1312cbf72f613218ff877f9338c); commits since the live backend:

- 9e6b8b64 fix: drop the removed Cardmarket historical exclusion spec from the worker SQL proof
- 6eb98f3f feat: order switch verdict judges the clean span by the orders compared
- eca55261 chore: remove the old eBay listing audit and CardTrader listing recovery inspection
- fce3d13d chore: remove four old marketplace files nothing imports
- 0c6e2d69 feat: Shop settings lists which products go where and how each marketplace prices
- cf7fc6d1 feat: Today shows stock going live
- a776172a feat: List stock shows what eBay lists next and how many wait for a slot

## Exact-source validation

Home VM validation passed from 2026-12-10T03:08:25Z to 2026-12-10T03:35:20Z (27 min) with check plan proof=true, browser=functional. Phases: install 53s, source 400s, local-stack 513s, backend-scripts 294s, proof-standard-a 282s, proof-standard-b 271s, proof-recovery 311s, proof-inventory 0s. Backend units: 5331 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261210T030745Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:9481fafc4883508f6a71d1cdfa6b6d380d54c21f2c9f30f87a2a6f982c88ee27
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:12e1a3c1f408d54c26d1f13fa0cd2941846a732358e9ee790d08bdf3539d2724 (881a734d3aee4e31588851af4d69330abe00d6fb), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-10T03:41:13Z; live verification pending.

## Verified completion

At 2026-12-10T03:49:28Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9481fafc4883508f6a71d1cdfa6b6d380d54c21f2c9f30f87a2a6f982c88ee27, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-10T03:50:11Z three consecutive uncached checks confirmed the exact backend and storefront identities.
