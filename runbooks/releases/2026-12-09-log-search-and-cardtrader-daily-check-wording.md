# One-off release: Log search and CardTrader daily check wording

GitHub Actions is billing-blocked. b5cab6c0 adds a read-only 90-day search to Today's activity log and stops the CardTrader daily check reporting never-sent listings as drift.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source b5cab6c0873ecba0165398f7fb07e70e2a3eb09e (archive SHA-256 f37e738c218adad052ab1cf06f3999e45eeda9808d1cbf42811c37c7942c8075); commits since the live backend:

- b5cab6c0 feat: search the activity log across the last 90 days (redesign Log screen)
- 51ca56ae fix: CardTrader daily check counts never-sent listings as recorded, not drift

## Exact-source validation

Home VM validation passed from 2026-12-09T00:50:19Z to 2026-12-09T01:16:02Z (26 min) with check plan proof=true, browser=functional. Phases: install 49s, source 377s, local-stack 487s, backend-scripts 281s, proof-standard-a 271s, proof-standard-b 257s, proof-recovery 304s, proof-inventory 0s. Backend units: 5304 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T004940Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:fc6dca5fd1dc175cb5d233dd32cc07cbb241171fb987d455d735411347d44c98
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:71bda119b76dad834c386f5117fb762368b1943dd0db1272c0b5a5cd84d37560 (ae6d4f35ac0c1cd9b0b72d2167e2e861d2b0a978), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T01:20:46Z; live verification pending.

## Verified completion

At 2026-12-09T01:23:05Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fc6dca5fd1dc175cb5d233dd32cc07cbb241171fb987d455d735411347d44c98, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T01:23:34Z three consecutive uncached checks confirmed the exact backend and storefront identities.
