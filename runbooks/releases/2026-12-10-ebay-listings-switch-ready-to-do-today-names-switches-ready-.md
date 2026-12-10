# One-off release: eBay listings switch-ready To-do; Today names switches ready to turn on

Switch readiness for phase 4 and the order switches

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 26455bfc2f19ffed46a190b1999e625a05d9703d (archive SHA-256 1a0ed88d065395f496ccf2c7fee4427467bddb7d73452d2dd308c481f056a79c); commits since the live backend:

- 26455bfc fix: Today's Ready to switch link strips /app correctly
- de5302d4 feat: Today names the switches ready to turn on
- 414e5933 feat: To-do says when the eBay listings switch is ready

## Exact-source validation

Home VM validation passed from 2026-12-10T07:25:45Z to 2026-12-10T07:51:45Z (26 min) with check plan proof=true, browser=functional. Phases: install 49s, source 394s, local-stack 497s, backend-scripts 281s, proof-standard-a 267s, proof-standard-b 259s, proof-recovery 305s, proof-inventory 0s. Backend units: 5326 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261210T072506Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:835da7782509f8f4b3dd65ba497474f5ec6a3897f34b0b5093121d0f6f83abe0
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b341675e03ad65e82da188c467ecf2a102890dbc7ccca5534e8025404e300648 (7c6384b4c58b1130c501ea8a8ba4caa1a929c4e3), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-10T07:56:20Z; live verification pending.

## Verified completion

At 2026-12-10T07:58:35Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:835da7782509f8f4b3dd65ba497474f5ec6a3897f34b0b5093121d0f6f83abe0, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-10T07:59:08Z three consecutive uncached checks confirmed the exact backend and storefront identities.
