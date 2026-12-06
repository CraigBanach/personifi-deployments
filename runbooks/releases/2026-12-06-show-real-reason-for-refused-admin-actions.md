# One-off release: Show real reason for refused admin actions

Medusa replaced every CONFLICT message with generic Idempotency-Key text, hiding why the Jet Cards sealed arrival was refused

Owner approval: "Get it out". Exact main source 63ce1f1cfa13ab9efd00367424746dc0a888210b (archive SHA-256 361fc9a44cf71bb9e30524bf17988e517d76b30ef3a94bc0ace47e5b6878fd85); commits since the live backend:

- 63ce1f1c fix: show the real reason for refused admin actions instead of Medusa's generic conflict text

## Exact-source validation

Home VM validation passed from 2026-12-06T18:29:04Z to 2026-12-06T18:53:08Z (24 min) with check plan proof=true, browser=functional. Phases: install 49s, source 320s, local-stack 413s, backend-scripts 276s, proof-standard-a 259s, proof-standard-b 247s, proof-recovery 289s, proof-inventory 0s. Backend units: 5163 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261206T182822Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:6d20c55bc35d2b3f67ae2bfd881fce4deb74bf22df641ef729d7d67a2fb06b6c
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:69c2b7b3e71b44eadc821256b4d1e220ece79e3a61380b838c2f56aa44d60546 (3b351ae0bc7d548d26459ed177305a1ebc48ddfd), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (e584628a58a2f5c82428eeb0feae27507c5fe0b2). No migrations.

## Managed rollout

Deployed on the Hostinger box through Coolify (tcg-store infra/coolify/deploy-release.sh): rolling updates of web and storefront (the old container serves until the new one is healthy) and a worker redeploy. Worker drain acknowledged zero active jobs before submission. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-06T18:53:42Z; live verification pending.

## Verified completion

At 2026-12-06T18:55:48Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-12-06T18:55:50Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: da32ad177aae59b7193fe1fb86235926ddcd6ea5.
