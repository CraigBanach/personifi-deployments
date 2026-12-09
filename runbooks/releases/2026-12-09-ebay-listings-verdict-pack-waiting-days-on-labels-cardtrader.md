# One-off release: eBay listings verdict, Pack waiting days on labels, CardTrader switch guard matches panel

Switch readiness for eBay listings and CardTrader orders; #322 waiting unseen

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 539cfa1dd129708dc330c46c3f6cbcf2b85fb5b6 (archive SHA-256 3309c8ea3f5d2c03f8f79eaeb3c36d1b415a6df5a3555336ab8023fc95a70e05); commits since the live backend:

- 539cfa1d fix: CardTrader orders switch guard uses the panel's Zero-waiting rule
- 6cc6ccfd feat: Pack says how long an order has waited for its label
- 7f0b7b85 feat: eBay listings verdict counts compared plans; dear ends are kept, not blockers

## Exact-source validation

Home VM validation passed from 2026-12-09T22:25:45Z to 2026-12-09T22:51:59Z (26 min) with check plan proof=true, browser=functional. Phases: install 48s, source 396s, local-stack 500s, backend-scripts 284s, proof-standard-a 276s, proof-standard-b 263s, proof-recovery 304s, proof-inventory 0s. Backend units: 5397 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T222504Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:9c50d92cc87db90349a752a38a6eacebc22a4336d51a8a7568db6faba7b082b2
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:5d25ce0e08d4fa515fadec53c44328009cbffb86b2467efe26321e2c9b15422f (8735695486619bfdc7e655a273443cb69a14df5c), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T22:57:05Z; live verification pending.

## Verified completion

At 2026-12-09T22:59:41Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9c50d92cc87db90349a752a38a6eacebc22a4336d51a8a7568db6faba7b082b2, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T22:59:55Z three consecutive uncached checks confirmed the exact backend and storefront identities.
