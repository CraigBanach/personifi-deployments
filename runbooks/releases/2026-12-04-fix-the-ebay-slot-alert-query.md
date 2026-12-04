# One-off release: Fix the eBay slot alert query

The hourly eBay slot alert check failed with a SQL syntax error since 8dc2de4e (outer SELECT around the UNION never opened), so no alert was sent.

Owner approval: "release it". Exact main source 3b351ae0bc7d548d26459ed177305a1ebc48ddfd (archive SHA-256 d48d194490e88cd672719ced4f988f56647086ada4bc632cf8204992d17c9f80); commits since the live backend:

- 3b351ae0 fix: eBay slot alert query wraps both problem kinds before filtering

## Exact-source validation

Home VM validation passed from 2026-12-04T13:30:51Z to 2026-12-04T13:55:07Z (24 min) with check plan proof=true, browser=functional. Phases: install 55s, source 326s, local-stack 421s, backend-scripts 275s, proof-standard-a 261s, proof-standard-b 247s, proof-recovery 288s, proof-inventory 0s. Backend units: 5160 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261204T133008Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:69c2b7b3e71b44eadc821256b4d1e220ece79e3a61380b838c2f56aa44d60546
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:d0f16f11b2f90e1ce023328ac8b66ced11458aa5b6e6d11bc22e116c7853285c (8dc2de4e32487468bef3de96bc5082c896a5899c), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (e584628a58a2f5c82428eeb0feae27507c5fe0b2). No migrations.

## Managed rollout

Deployed on the Hostinger box through Coolify (tcg-store infra/coolify/deploy-release.sh): rolling updates of web and storefront (the old container serves until the new one is healthy) and a worker redeploy. Worker drain acknowledged zero active jobs before submission. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-04T13:56:27Z; live verification pending.

## Verified completion

At 2026-12-04T13:57:48Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-12-04T13:57:50Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: a91f56b360010c384a3c6eb1f0bd77f7c677db62.
