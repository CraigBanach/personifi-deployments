# One-off release: To-do names tracked buyers no postage rule covers

Postage rule gap found with #382

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 99ca3a1b7e01ba1812f95f5901ea00101d0e4dcb (archive SHA-256 d7bafdfdf85e5e482af65e6846338d1145c47246afa5ee82e8e4949071a83323); commits since the live backend:

- 99ca3a1b feat(todo): name tracked marketplace buyers no postage rule gives tracking

## Exact-source validation

Home VM validation passed from 2026-12-20T04:23:33Z to 2026-12-20T04:36:11Z (13 min) with check plan proof=true, browser=functional. Phases: install 50s, source 239s, proof-standard-a 381s, proof-recovery 400s, proof-standard-b 414s, backend-scripts 416s, local-stack 466s, proof-inventory 1s. Backend units: 5666 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 579 passed exactly once (232 standard-a, 194 standard-b, 153 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261220T042252Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:466e164a29423f78708b6b61f38270bcae80631720962e8aeb151fa24bcb9b57
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f2600674b90fa095a00ace3c309f61a0cd60d1ea0f290f6962537f4a65a1fa6c (661739158e119503713facac4ecb7ea574d5b793), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-20T04:38:23Z; live verification pending.

## Verified completion

At 2026-12-20T04:40:35Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:466e164a29423f78708b6b61f38270bcae80631720962e8aeb151fa24bcb9b57, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-20T04:41:11Z three consecutive uncached checks confirmed the exact backend and storefront identities.
