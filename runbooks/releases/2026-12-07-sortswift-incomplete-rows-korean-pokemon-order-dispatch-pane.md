# One-off release: SortSwift incomplete rows + Korean Pokemon; order dispatch panel fix

7 Dec SortSwift export failed on blank rarity; Korean Pokemon unsupported; preview pagination; fc88f947 order page dispatch panel fix

Owner approval: "Get this to prd". Exact main source 719c212d51c87e3f53d31ca3e952e1f1f19088bc (archive SHA-256 51a9b424d3fe365549f80d0752274bf0eccd4c6a7016b00d67eac386f32a29c5); commits since the live backend:

- 719c212d feat: SortSwift import copes with incomplete rows and Korean Pokemon
- fc88f947 fix: order page dispatch panel no longer errors on unfulfilled website orders

## Exact-source validation

Home VM validation passed from 2026-12-07T11:09:52Z to 2026-12-07T11:34:47Z (25 min) with check plan proof=true, browser=full. Phases: install 63s, source 349s, local-stack 520s, backend-scripts 286s, proof-standard-a 263s, proof-standard-b 247s, proof-recovery 284s, proof-inventory 0s. Backend units: 5177 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261207T110912Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:856466a72bd542614c5c9241f25795dc84a00790869a921954dacc57dedff6da
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c28385610e9e0c626c7729ed0b039ccf9e0ed3b2ccd7f452272847cded6b0c23 (2a5fa981525b812f4122e6212f43b57210ab36d3), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (e584628a58a2f5c82428eeb0feae27507c5fe0b2). No migrations.

## Managed rollout

Deployed on the Hostinger box through Coolify (tcg-store infra/coolify/deploy-release.sh): rolling updates of web and storefront (the old container serves until the new one is healthy) and a worker redeploy. Worker drain acknowledged zero active jobs before submission. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-07T11:35:25Z; live verification pending.

## Verified completion

At 2026-12-07T11:37:14Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-12-07T11:37:16Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: f692a0c646d3f9c590b94c6081298dd044ca05de.
