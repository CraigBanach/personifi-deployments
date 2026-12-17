# One-off release: eBay creations wait when the planner switch cannot be read

A failed read fell back to the old shortlist, which could list what the new plan left out

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 1674474551409044b5d0f0584f3f53fcd43d8499 (archive SHA-256 67d1189a61a7e8c6e519ca3b6afa15bc33a120c382c63e040a2652d9f4d0ac36); commits since the live backend:

- 16744745 eBay creations: wait, not fall back, when the planner switch cannot be read
- 69a6db61 Homepage set rotation: mark the timer running without setState in the effect body
- 80d44893 test(storefront): allow 30 s for the footer logo click to reach /gb
- 36aecb36 Homepage set rotation: report playing only once its timer runs
- 1d724904 test(storefront): wait up to 30 s for the add button to hydrate

## Exact-source validation

Home VM validation passed from 2026-12-17T16:59:02Z to 2026-12-17T17:11:31Z (12 min) with check plan proof=true, browser=functional. Phases: install 50s, source 235s, proof-standard-a 386s, backend-scripts 405s, proof-standard-b 414s, proof-recovery 449s, local-stack 463s, proof-inventory 0s. Backend units: 5740 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T165822Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:45a30d99e6ce0ef21a15cc4b549a23260f2af8b7438d533aaf8a13acfe62fcf3
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:55dcf2e3027c1fdf6251889ad767d69fa9cd69dd87c62ecfa3d3b94436ca5dab (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c06fa46afe356d745be30453dc040b1dd1698d62f0c4aa9ab2ebf081e0068066 (0bc874073eb2e3ea536c0db7920c164813dffaa1), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:55dcf2e3027c1fdf6251889ad767d69fa9cd69dd87c62ecfa3d3b94436ca5dab (69a6db61887b84ddad567299d523e1794e0e86bd). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T17:13:54Z; live verification pending.

## Verified completion

At 2026-12-17T17:16:07Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:45a30d99e6ce0ef21a15cc4b549a23260f2af8b7438d533aaf8a13acfe62fcf3, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:55dcf2e3027c1fdf6251889ad767d69fa9cd69dd87c62ecfa3d3b94436ca5dab; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T17:16:43Z three consecutive uncached checks confirmed the exact backend and storefront identities.
