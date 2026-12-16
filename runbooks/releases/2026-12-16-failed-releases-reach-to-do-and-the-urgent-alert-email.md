# One-off release: Failed releases reach To-do and the urgent alert email

On 16 Dec a failed release left the worker down 2.5 hours and told nobody.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source c3edb0a4120fd5044abd4aa121eddb34d97d5266 (archive SHA-256 d0935a79ce89faf509cc97e09967ab76dae418799ac8fd448ced3b2efacce6cd); commits since the live backend:

- c3edb0a4 feat(release): a failed release reaches To-do and the urgent alert email
- 4c171c38 fix(release): the backend worker comes back by itself

## Exact-source validation

Home VM validation passed from 2026-12-16T21:27:00Z to 2026-12-16T21:41:23Z (14 min) with check plan proof=true, browser=full. Phases: install 49s, source 238s, backend-scripts 417s, proof-standard-a 427s, proof-standard-b 451s, proof-recovery 479s, local-stack 575s, proof-inventory 0s. Backend units: 5712 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261216T212620Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:8fe1898f723142a5c78236a1523397a27d21873d3d0dc94d00c6e9c5c5c9d39c
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:2da2c244ffaae2d92fd0cec2bcc4f621a97172cf3276f6c8a1d746354fc3a122 (e50670afc710a4ceba15312a613452b9bff16984), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261216233000ReleaseOutcomes.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T21:43:18Z; live verification pending.

## Verified completion

At 2026-12-16T21:45:58Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:8fe1898f723142a5c78236a1523397a27d21873d3d0dc94d00c6e9c5c5c9d39c, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T21:46:37Z three consecutive uncached checks confirmed the exact backend and storefront identities.
