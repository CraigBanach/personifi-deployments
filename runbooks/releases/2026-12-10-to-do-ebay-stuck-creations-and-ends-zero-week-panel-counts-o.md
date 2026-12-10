# One-off release: To-do: eBay stuck creations and ends; Zero week panel counts only real waiting sales

Phase 6 prep: problems only on the old Channels page now reach To-do; Zero week accuracy before the CardTrader orders switch

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source cd4918987be64ad0dae6070f847ea4f0f81ed3d3 (archive SHA-256 b982f3b804f95aab0cef7f5626cdc7a21e3aab29300fe3518beef074881da12f); commits since the live backend:

- cd491898 fix: Zero week panel drops review sales a weekly batch has taken
- b9e24efa fix: Zero week panel counts only Zero sales still holding stock
- a22e8521 feat: To-do lists eBay creations and ends that stopped part-way

## Exact-source validation

Home VM validation passed from 2026-12-10T06:15:12Z to 2026-12-10T06:41:44Z (27 min) with check plan proof=true, browser=functional. Phases: install 51s, source 410s, local-stack 517s, backend-scripts 291s, proof-standard-a 271s, proof-standard-b 259s, proof-recovery 305s, proof-inventory 0s. Backend units: 5324 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261210T061433Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:b789d68e25d7ee4ada1f6f24969e4a8608f0728332ab3c70e8cc283754718a0f
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f570792a19694a69b6b6b711d653c7a19cb42be6f214a64cd0afd6c72c203216 (8c3d75c0288e63c9e2135ec3f643f8983e6e23bf), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-10T06:46:21Z; live verification pending.

## Verified completion

At 2026-12-10T06:48:31Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b789d68e25d7ee4ada1f6f24969e4a8608f0728332ab3c70e8cc283754718a0f, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-10T06:49:08Z three consecutive uncached checks confirmed the exact backend and storefront identities.
