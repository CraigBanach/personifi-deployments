# One-off release: Cardmarket clears stale submissions, order switch verdict, product Marketplaces panel shows where and when, Pack flags unpicked paid orders

Enduring Innocence fenced from Cardmarket since 14 Nov; readiness and listing visibility for the owner

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 75efd3f99879d6dbcb1b0252eba92cd83a2ef2e8 (archive SHA-256 2b45831bb212c7f76cc5e4c3a5ff2895246ded91f86ac4c3b462d147e11e4769); commits since the live backend:

- 75efd3f9 feat: Pack screen flags paid orders waiting two days or more to be picked
- c6b4a1cb feat: product Marketplaces panel says where and when an in-stock item will list
- 1733591a fix: order switch verdict waits for open differences and enough orders
- 9d3ecaf2 fix: Cardmarket clears old submissions that never became an article

## Exact-source validation

Home VM validation passed from 2026-12-09T17:31:16Z to 2026-12-09T17:57:36Z (26 min) with check plan proof=true, browser=functional. Phases: install 49s, source 399s, local-stack 504s, backend-scripts 285s, proof-standard-a 277s, proof-standard-b 263s, proof-recovery 301s, proof-inventory 0s. Backend units: 5389 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T173036Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:d72e139003764eccb7e53437eac4fe8b40cb7a8a6ec9bc5c7c76ab20661d428c
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:244ffd2aefbabb28871b58621084241e5cbe8ea6ba0f9c3085cda4948860201c (03cc9c5f20a2c1ced4ddb89f1581828fc12e8fb2), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T18:03:49Z; live verification pending.

## Verified completion

At 2026-12-09T18:07:16Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:d72e139003764eccb7e53437eac4fe8b40cb7a8a6ec9bc5c7c76ab20661d428c, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T18:07:38Z three consecutive uncached checks confirmed the exact backend and storefront identities.
