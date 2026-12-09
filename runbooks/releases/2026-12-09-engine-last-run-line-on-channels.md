# One-off release: Engine last-run line on Channels

GitHub Actions is billing-blocked. 06b5098c shows on the Channels stock-engine panel when stock and orders last finished a run, with the latest error if one failed. Read-only UI.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 06b5098c7f96f8cd0994db8dface77869d4247d2 (archive SHA-256 3d5bdf3fe4d49a8523c1db998416afbef20a24b37c7ffd56eeac459bfc04a8fd); commits since the live backend:

- 06b5098c feat: Channels engine panel shows when stock and orders last finished a run

## Exact-source validation

Home VM validation passed from 2026-12-09T02:09:58Z to 2026-12-09T02:35:55Z (26 min) with check plan proof=true, browser=functional. Phases: install 49s, source 383s, local-stack 493s, backend-scripts 284s, proof-standard-a 276s, proof-standard-b 260s, proof-recovery 302s, proof-inventory 0s. Backend units: 5307 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T020918Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:31de761f9fdc4275fb5aacc6c26117ee62a5b0b9155d56e0e57497edf4f1db45
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f0f6bea250638f832df26f97ba8f7063281a2176a06103a200898ecfb06fe6e1 (8ec8f8d291563966172abf1ffffb67a0607276f1), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T02:40:59Z; live verification pending.

## Verified completion

At 2026-12-09T02:43:00Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:31de761f9fdc4275fb5aacc6c26117ee62a5b0b9155d56e0e57497edf4f1db45, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T02:43:16Z three consecutive uncached checks confirmed the exact backend and storefront identities.
