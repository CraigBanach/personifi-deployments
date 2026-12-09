# One-off release: To-do for marketplace orders paid two days ago and not picked; phase 6 removal inventory doc

Cardmarket #334 paid 8 Dec and unpicked with no to-do; phase 6 prep

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 7602f6964b5fd416827b1ab9345d675696ffd44f (archive SHA-256 6e958e9edf86f990bda48314ff0411f5f6befb9a2fbf6f8757e2658ae5a00baa); commits since the live backend:

- 7602f696 feat: to-do for marketplace orders paid two days ago and not picked
- 4f0607c9 docs: eBay fees and revenue already follow new-core orders
- 70fe011f docs: phase 6 removal inventory of the old marketplace layer

## Exact-source validation

Home VM validation passed from 2026-12-09T18:45:03Z to 2026-12-09T19:11:22Z (26 min) with check plan proof=true, browser=functional. Phases: install 46s, source 398s, local-stack 504s, backend-scripts 288s, proof-standard-a 275s, proof-standard-b 264s, proof-recovery 304s, proof-inventory 0s. Backend units: 5389 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T184421Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:e64c3525f6ae03529e699533340978e1158b05d0cacbca8e0d6eae1049520b77
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1dffb0d9d561a27f7da1df5a505bcf3373f9080dd1ec0b36be0031bcb93e5e3a (bcbe6482149a71b88c631775a830f381fe151b20), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T19:16:54Z; live verification pending.

## Verified completion

At 2026-12-09T19:19:27Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e64c3525f6ae03529e699533340978e1158b05d0cacbca8e0d6eae1049520b77, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T19:19:41Z three consecutive uncached checks confirmed the exact backend and storefront identities.
