# One-off release: Engine stall alerts

GitHub Actions is billing-blocked. 8ec8f8d2 records each new-core stock and order run's last success and error (additive migration) and raises an urgent Actions item when a switched engine stops finishing runs.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 8ec8f8d291563966172abf1ffffb67a0607276f1 (archive SHA-256 d0d805fccb697a90708e7d63d1787a3bcee8f4abd6f53272f3fae4d3d5dca9a8); commits since the live backend:

- 8ec8f8d2 feat: Actions says when a new-core engine stops finishing runs

## Exact-source validation

Home VM validation passed from 2026-12-09T01:24:54Z to 2026-12-09T01:50:47Z (26 min) with check plan proof=true, browser=functional. Phases: install 52s, source 377s, local-stack 485s, backend-scripts 285s, proof-standard-a 273s, proof-standard-b 259s, proof-recovery 303s, proof-inventory 0s. Backend units: 5307 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T012415Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:f0f6bea250638f832df26f97ba8f7063281a2176a06103a200898ecfb06fe6e1
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fc6dca5fd1dc175cb5d233dd32cc07cbb241171fb987d455d735411347d44c98 (b5cab6c0873ecba0165398f7fb07e70e2a3eb09e), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261209010000MarketplaceEngineHeartbeat.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T01:55:57Z; live verification pending.

## Verified completion

At 2026-12-09T01:58:42Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f0f6bea250638f832df26f97ba8f7063281a2176a06103a200898ecfb06fe6e1, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T01:59:15Z three consecutive uncached checks confirmed the exact backend and storefront identities.
