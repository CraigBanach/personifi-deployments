# One-off release: Cardmarket unconfirmed causes on To-do; orders-switch fence tests

Name why Cardmarket cards were held; pin old readers switch gates

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source f2aad359164e636893b2f656ba699a3e8f874eb9 (archive SHA-256 eb1adfb75ce56ecce2aff17c976f0ffdd3cb6136a2db7edaeeacc16cc3a599d5); commits since the live backend:

- f2aad359 feat: say why newly unconfirmed Cardmarket cards were not confirmed
- 3d79f800 docs: note sales-revenue does not yet read new-core eBay orders (unused)
- 7a3de530 test: eBay processing checks the orders switch before importing
- e4eead77 test: pin the old order readers' orders-switch fences
- 784dce4e docs: ebay-stock-push already returns early on the new stock engine
- b74c08f2 docs: phase 6 inventory lists each old scheduled job and what it waits on

## Exact-source validation

Home VM validation passed from 2026-12-10T08:09:05Z to 2026-12-10T08:35:12Z (26 min) with check plan proof=true, browser=functional. Phases: install 51s, source 393s, local-stack 494s, backend-scripts 283s, proof-standard-a 271s, proof-standard-b 260s, proof-recovery 304s, proof-inventory 0s. Backend units: 5334 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261210T080826Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:8e6795ba1f8d98749daafd12ed8d1c58cc823812a9da2c310d2c7106c720b79b
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:835da7782509f8f4b3dd65ba497474f5ec6a3897f34b0b5093121d0f6f83abe0 (26455bfc2f19ffed46a190b1999e625a05d9703d), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-10T08:39:51Z; live verification pending.

## Verified completion

At 2026-12-10T08:42:31Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:8e6795ba1f8d98749daafd12ed8d1c58cc823812a9da2c310d2c7106c720b79b, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-10T08:43:09Z three consecutive uncached checks confirmed the exact backend and storefront identities.
