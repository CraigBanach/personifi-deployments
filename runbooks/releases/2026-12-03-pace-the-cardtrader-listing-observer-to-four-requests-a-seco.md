# One-off release: Pace the CardTrader listing observer to four requests a second

After 0afb8233 the observer waited for quota slots, but at ~18 requests/s CardTrader still answered HTTP 429 (3 Dec 11:30, 11:40). The read-only observer now leaves at least 250 ms between requests.

Owner approval: "Release the fix also". Exact main source 91e294168fb4e7dc71330145b66633c27e95f0a1 (archive SHA-256 ec96eed9bc35d57df6fc6982bbfcbf9070bb84162d386fb3da1986233634352a); commits since the live backend:

- 91e29416 fix: pace the CardTrader listing observer to four requests a second

## Exact-source validation

Home VM validation passed from 2026-12-03T12:14:46Z to 2026-12-03T12:38:48Z (24 min) with check plan proof=true, browser=functional. Phases: install 48s, source 311s, local-stack 420s, backend-scripts 263s, proof-standard-a 264s, proof-standard-b 255s, proof-recovery 296s, proof-inventory 0s. Backend units: 5124 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261203T121406Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:b15d6318908fecf72ece3b65493f6db1a4adcf0804f6ff29a0b324afe0269e97
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e0a8a5ac31dfed92e06e97cf531cb1c4b94b9f19bb7791ec6bff785c2bed2bed (0afb8233a19c73d450a3e8bf8dfb5cefbed6ff55), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (e584628a58a2f5c82428eeb0feae27507c5fe0b2). No migrations.

## Managed rollout

Deployed on the Hostinger box through Coolify (tcg-store infra/coolify/deploy-release.sh): rolling updates of web and storefront (the old container serves until the new one is healthy) and a worker redeploy. Worker drain acknowledged zero active jobs before submission. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-03T12:39:25Z; live verification pending.

## Verified completion

At 2026-12-03T12:40:51Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-12-03T12:40:52Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: e8289ece0e5bb085c6781e69fb180dfd7a3753ce.
