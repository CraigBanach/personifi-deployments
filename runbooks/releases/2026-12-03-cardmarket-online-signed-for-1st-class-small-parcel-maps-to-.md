# One-off release: Cardmarket online Signed For 1st Class small parcel maps to Click & Drop

Cardmarket order #297 chose 'UK Signed For Small Parcel (1st Class) (Online)', which had no reviewed Click & Drop mapping, so postage preparation stopped. The online label now maps to the same OLP1SF small-parcel signed service as the non-online one. First release onto the Coolify box.

Owner approval: "release it". Exact main source 8f245fcd63a170eb7acd6b94d174d788136749d4 (archive SHA-256 85a86c0014a4e7ebbc7041d490b21cec8e57153830e17023fb9ec8892fda573e); commits since the live backend:

- 8f245fcd fix: map Cardmarket's online Signed For 1st Class small parcel to Click & Drop

## Exact-source validation

Home VM validation passed from 2026-12-03T10:25:54Z to 2026-12-03T10:49:03Z (23 min) with check plan proof=true, browser=functional. Phases: install 49s, source 298s, local-stack 400s, backend-scripts 255s, proof-standard-a 256s, proof-standard-b 244s, proof-recovery 284s, proof-inventory 1s. Backend units: 5122 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261203T102514Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:5d10f27e6153c4e036700399e63d9590c56859af499d7e95b75e25214986ff6d
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:0a461016e8353c147d216cfd1ede59e9e3a4d5c872262326b1c75fe7b04a8954 (e584628a58a2f5c82428eeb0feae27507c5fe0b2), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (e584628a58a2f5c82428eeb0feae27507c5fe0b2). No migrations.

## Managed rollout

Deployed on the Hostinger box through Coolify (tcg-store infra/coolify/deploy-release.sh): rolling updates of web and storefront (the old container serves until the new one is healthy) and a worker redeploy. Worker drain acknowledged zero active jobs before submission. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-03T10:49:30Z; live verification pending.

## Verified completion

At 2026-12-03T10:50:54Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-12-03T10:50:56Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: df5abbcfe354c9c9efceee5f90a052e3aea6ee25.
