# One-off release: Close Click & Drop review rows once posted, picked-not-posted to-do fix, eBay plan keeps dear listings

FS142/157/257 stuck in review; picked lines read wrongly; safety for the eBay listings switch

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source d0aa87d7a6bf74927cce587730a0f1c0d3b8a3fe (archive SHA-256 91f8519eac3a07489cda1cb1c90ee0ba1bf31176fcf794b7d91d6665fbd69c9c); commits since the live backend:

- d0aa87d7 feat: switched-on eBay plan keeps dear listings the old planner would keep
- 473881b2 fix: new core order to-do reads picked lines as stored, and flags picked-not-posted
- d401ef09 fix: close Click & Drop review rows once the order is posted in Medusa

## Exact-source validation

Home VM validation passed from 2026-12-09T20:39:16Z to 2026-12-09T21:05:41Z (26 min) with check plan proof=true, browser=functional. Phases: install 52s, source 398s, local-stack 508s, backend-scripts 290s, proof-standard-a 275s, proof-standard-b 262s, proof-recovery 306s, proof-inventory 0s. Backend units: 5394 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T203833Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:2dffb798f73168c0d3c2c7c7cf5eb3adf083e30beed442bd952780f686e6c923
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:aea505482fe6dd8f91162ec25bf0713d220ff63d7105720544445e3da3e3f056 (86aabe97f37ab326f17aca17c49677cc91d58964), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T21:10:46Z; live verification pending.

## Verified completion

At 2026-12-09T21:13:05Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:2dffb798f73168c0d3c2c7c7cf5eb3adf083e30beed442bd952780f686e6c923, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T21:13:35Z three consecutive uncached checks confirmed the exact backend and storefront identities.
