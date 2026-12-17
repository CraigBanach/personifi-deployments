# One-off release: Homepage set rotation: report playing only once its timer runs

Race refused a release on 10 Dec (homepage rotation test); lint fix for 36aecb36

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 69a6db61887b84ddad567299d523e1794e0e86bd (archive SHA-256 4aede3efbc6f51c1ff83c72ef03e4757fa9482b69968b5c4ecdcd451c6cf92ea); commits since the live backend:

- 69a6db61 Homepage set rotation: mark the timer running without setState in the effect body
- 80d44893 test(storefront): allow 30 s for the footer logo click to reach /gb
- 36aecb36 Homepage set rotation: report playing only once its timer runs
- 1d724904 test(storefront): wait up to 30 s for the add button to hydrate

## Exact-source validation

Home VM validation passed from 2026-12-17T16:37:18Z to 2026-12-17T16:49:07Z (12 min) with check plan proof=false, browser=full. Phases: install 55s, source 242s, backend-scripts 288s, local-stack 411s. Backend units: 5739 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Not required by the change plan

Not run, by the change plan: multichannel stock proof (no backend runtime change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T163639Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c06fa46afe356d745be30453dc040b1dd1698d62f0c4aa9ab2ebf081e0068066 (unchanged)
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:55dcf2e3027c1fdf6251889ad767d69fa9cd69dd87c62ecfa3d3b94436ca5dab

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c06fa46afe356d745be30453dc040b1dd1698d62f0c4aa9ab2ebf081e0068066 (0bc874073eb2e3ea536c0db7920c164813dffaa1), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T16:50:27Z; live verification pending.

## Verified completion

At 2026-12-17T16:52:16Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c06fa46afe356d745be30453dc040b1dd1698d62f0c4aa9ab2ebf081e0068066, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:55dcf2e3027c1fdf6251889ad767d69fa9cd69dd87c62ecfa3d3b94436ca5dab; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T16:52:45Z three consecutive uncached checks confirmed the exact backend and storefront identities.
