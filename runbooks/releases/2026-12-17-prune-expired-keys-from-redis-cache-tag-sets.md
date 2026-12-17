# One-off release: Prune expired keys from Redis cache tag sets

Busy cache tags held 16-22k expired keys (99% of 225,922 members stale); each product.updated reads the whole set and 50 at once ran the web backend out of memory on 16 Dec. Check and removal are one Lua script per batch so a re-cached key is never dropped from its tag.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 9dcca7013cbca883a965c2a1d0cc43dfe1b115cc (archive SHA-256 74aaaa048ed351b36415c8ae91287e2e792a142dd62439273690e45eafa10581); commits since the live backend:

- 9dcca701 fix(cache): check and remove expired tag members atomically
- 255fc028 fix(cache): prune expired keys from Redis cache tag sets every 15 minutes

## Exact-source validation

Home VM validation passed from 2026-12-17T00:55:58Z to 2026-12-17T01:10:14Z (14 min) with check plan proof=true, browser=functional. Phases: install 53s, source 269s, backend-scripts 460s, proof-standard-a 462s, proof-standard-b 482s, proof-recovery 513s, local-stack 532s, proof-inventory 0s. Backend units: 5737 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T005519Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:bfdc26a5ea583030f330d067d9f52343d2fa89fc76c0fad4a23c1261ac2eccd6
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:15d7b900e8d8a202e7b5e08548e6ea2469beb39219917476ea1081fb951a27bf (702f3e2002a087c059dc17e24cc5ff25a79c988e), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T01:12:14Z; live verification pending.

## Verified completion

At 2026-12-17T01:14:41Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:bfdc26a5ea583030f330d067d9f52343d2fa89fc76c0fad4a23c1261ac2eccd6, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T01:15:02Z three consecutive uncached checks confirmed the exact backend and storefront identities.
