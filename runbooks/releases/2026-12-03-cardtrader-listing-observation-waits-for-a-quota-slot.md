# One-off release: CardTrader listing observation waits for a quota slot

Since the 3 Dec cutover the local database lets the read-only CardTrader observer fill the shared 180 requests/10 s quota, and every 10-minute run was abandoned. It now waits up to 30 s for a slot; the quota is unchanged.

Owner approval: "yes (release 0afb8233)". Exact main source 0afb8233a19c73d450a3e8bf8dfb5cefbed6ff55 (archive SHA-256 586f0d34cf6f89be42dac299893e7f03fa6b6a2121804a7245e701e00e66c6c9); commits since the live backend:

- 0afb8233 fix: CardTrader listing observation waits for a quota slot instead of failing

## Exact-source validation

Home VM validation passed from 2026-12-03T10:56:44Z to 2026-12-03T11:19:50Z (23 min) with check plan proof=true, browser=functional. Phases: install 53s, source 294s, local-stack 393s, backend-scripts 251s, proof-standard-a 258s, proof-standard-b 243s, proof-recovery 283s, proof-inventory 0s. Backend units: 5123 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261203T105605Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:e0a8a5ac31dfed92e06e97cf531cb1c4b94b9f19bb7791ec6bff785c2bed2bed
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:5d10f27e6153c4e036700399e63d9590c56859af499d7e95b75e25214986ff6d (8f245fcd63a170eb7acd6b94d174d788136749d4), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (e584628a58a2f5c82428eeb0feae27507c5fe0b2). No migrations.

## Managed rollout

Deployed on the Hostinger box through Coolify (tcg-store infra/coolify/deploy-release.sh): rolling updates of web and storefront (the old container serves until the new one is healthy) and a worker redeploy. Worker drain acknowledged zero active jobs before submission. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-03T11:20:19Z; live verification pending.

## Verified completion

At 2026-12-03T11:21:40Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-12-03T11:21:41Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: 618b2165258bbc7d7b66bb5eedf6b721ed1a1812.
