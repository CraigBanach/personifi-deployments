# One-off release: Faster stalled-engine alerts

GitHub Actions is billing-blocked. 632acab5 flags a stalled eBay engine after 10 minutes (CardNexus 15) and runs the urgent alert job every 5 minutes, so the owner hears within about 15 minutes instead of 45.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 632acab5fb036101d1a5a7c028a5ee986f0368de (archive SHA-256 2442fcbba4813f2c39674b6482a424f45410e3938d34febb9850064907c0c7d3); commits since the live backend:

- 632acab5 fix: stalled-engine alerts reach the owner within about 15 minutes

## Exact-source validation

Home VM validation passed from 2026-12-09T10:00:22Z to 2026-12-09T10:24:54Z (25 min) with check plan proof=true, browser=functional. Phases: install 47s, source 341s, local-stack 430s, backend-scripts 280s, proof-standard-a 262s, proof-standard-b 248s, proof-recovery 288s, proof-inventory 1s. Backend units: 5308 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T095943Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:19028a7f7bd6d8f85460b77d77e7eb7672392fa213642225c7e1a7f31a9249ff
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:145ee734bf0c14980d5f83a03c01123a0aa2eb469fbc1a14d12a6ff4a8895715 (64e83204a7aa44d5c7bcece85914e700c91e1a66), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T10:30:13Z; live verification pending.

## Verified completion

At 2026-12-09T10:33:08Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:19028a7f7bd6d8f85460b77d77e7eb7672392fa213642225c7e1a7f31a9249ff, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T10:33:32Z three consecutive uncached checks confirmed the exact backend and storefront identities.
