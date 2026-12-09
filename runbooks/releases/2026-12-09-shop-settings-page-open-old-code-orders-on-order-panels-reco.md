# One-off release: Shop settings page, open old-code orders on order panels, Record as posted for Cardmarket

Phase 5 settings screen; phase 6 readiness; #157 needed an SSH script, now an order-page button

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 86aabe97f37ab326f17aca17c49677cc91d58964 (archive SHA-256 d8478411007bbea10a6d09852448df71b0a7028c654f6354c162ce0c01b36a03); commits since the live backend:

- 86aabe97 feat: Record as posted button for Cardmarket orders whose despatch never reached Medusa
- 3cb8da96 feat: switched order panels name open old-code orders (phase 6 readiness)
- 6cbd2625 feat: Shop settings page lists every setting and where it is changed

## Exact-source validation

Home VM validation passed from 2026-12-09T20:00:33Z to 2026-12-09T20:28:14Z (28 min) with check plan proof=true, browser=full. Phases: install 49s, source 438s, local-stack 639s, backend-scripts 325s, proof-standard-a 276s, proof-standard-b 265s, proof-recovery 304s, proof-inventory 0s. Backend units: 5393 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261209T195955Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:aea505482fe6dd8f91162ec25bf0713d220ff63d7105720544445e3da3e3f056
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6654cd0f196a8a7d1af32e75a2011d5038765f249fdcd745188d8d9e696d8374 (78e04e9f38f744c8642d7c1fa833fa2b72b2484d), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T20:33:31Z; live verification pending.

## Verified completion

At 2026-12-09T20:37:27Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:aea505482fe6dd8f91162ec25bf0713d220ff63d7105720544445e3da3e3f056, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T20:37:51Z three consecutive uncached checks confirmed the exact backend and storefront identities.
