# One-off release: To-do: old eBay listings that renew because the shop can't end them

About 9 a day use monthly slots pending owner decision

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 2d47bc683e5935e9abad54cfbdb2914a448c064f (archive SHA-256 4ddc49a0095595975717e4cfa1223bca2e067deede51e535ac3011c92fb87138); commits since the live backend:

- 2d47bc68 To-do: old eBay listings that renew because the shop can't end them
- 29a22c14 home-proof: end with a PASSED/FAILED line to wait on
- 0b91ac22 docs: attachment settlement removal proof green

## Exact-source validation

Home VM validation passed from 2026-12-17T14:38:26Z to 2026-12-17T14:51:21Z (13 min) with check plan proof=true, browser=functional. Phases: install 66s, source 243s, proof-standard-a 391s, backend-scripts 405s, proof-standard-b 421s, proof-recovery 457s, local-stack 464s, proof-inventory 0s. Backend units: 5738 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T143745Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:1d06f87cf81b5517a56abf843cb5bac52fadc9f2630bc557c09246f970ca1e2e
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7b702c70474e78c941b5ec772a524a9cfb86f7dddb7039a4bad4cdbc7d068bd1 (c219c4fca5a5d7583f1c9b35c697751d39e1a457), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T14:53:13Z; live verification pending.

## Verified completion

At 2026-12-17T14:55:10Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1d06f87cf81b5517a56abf843cb5bac52fadc9f2630bc557c09246f970ca1e2e, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T14:55:30Z three consecutive uncached checks confirmed the exact backend and storefront identities.
