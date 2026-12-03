# One-off release: Chinese Pokemon intake + collection-buy link fix

Import Pokemon Chinese SortSwift rows as Pokemon; let collection buys link batches that repeat same-session source references; refresh collection-buy dropdown on preview

Owner approval: "Owner said 'Get it released' (3 Dec 2026)". Exact main source cbdd5ae019e2653522a5ff0985df9b21d490e764 (archive SHA-256 5807394aaa57f58f5659dcf6423c305e23063a96c44d6fdb8b9a69efac212257); commits since the live backend:

- cbdd5ae0 fix(purchasing): accept SortSwift batches that repeat a source reference for same-session copies
- 922b36cd feat(intake): import Chinese Pokemon cards as Pokemon; refresh collection buys on preview

## Exact-source validation

Home VM validation passed from 2026-12-03T20:07:45Z to 2026-12-03T20:34:34Z (27 min) with check plan proof=true, browser=full. Phases: install 98s, source 374s, local-stack 581s, backend-scripts 294s, proof-standard-a 284s, proof-standard-b 261s, proof-recovery 295s, proof-inventory 0s. Backend units: 5129 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261203T200703Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:61b2f6e2b8869400395a3929e82c3a46d0d654b1ed492e93966fe5f736f0d341
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:d6ff9eab6aa2e297e1e0f1087f57acb7123662c54989a842e867aa1014dfc282 (b737e71bfb233fbd72b4668834793fc96e92aedd), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (e584628a58a2f5c82428eeb0feae27507c5fe0b2). No migrations.

## Managed rollout

Deployed on the Hostinger box through Coolify (tcg-store infra/coolify/deploy-release.sh): rolling updates of web and storefront (the old container serves until the new one is healthy) and a worker redeploy. Worker drain acknowledged zero active jobs before submission. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-03T20:36:17Z; live verification pending.

## Verified completion

At 2026-12-03T20:37:46Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-12-03T20:37:47Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: 9a91c5086c8d040afd1775446ad89573eeee9f49.
