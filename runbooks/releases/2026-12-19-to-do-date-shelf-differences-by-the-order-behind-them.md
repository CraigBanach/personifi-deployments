# One-off release: To-do: date shelf differences by the order behind them

A November difference showed as new on 9 Dec

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source e682adcebddb425a9091c7d8c4a91b45c808e485 (archive SHA-256 3ee3a5329f5ece8804a9386b9683817e110341d982ad28358e12f06c48e29892); commits since the live backend:

- e682adce To-do: date shelf differences by the order behind them

## Exact-source validation

Home VM validation passed from 2026-12-19T17:43:13Z to 2026-12-19T17:57:47Z (15 min) with check plan proof=true, browser=functional. Phases: install 52s, source 273s, proof-standard-a 454s, backend-scripts 474s, proof-standard-b 487s, proof-recovery 520s, local-stack 547s, proof-inventory 0s. Backend units: 5780 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T174232Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:835759f937069fd4f792c452182a987d5c8aa32ee90487b7e08316b888328483
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:37d16fd210c448b002a06d65f7eb3b26f4a3bd61379b7529b006126df30467f9 (748c70114610a2630b376e302faa6cc1209ccbe0), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T17:59:40Z; live verification pending.

## Verified completion

At 2026-12-19T18:02:11Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:835759f937069fd4f792c452182a987d5c8aa32ee90487b7e08316b888328483, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T18:02:29Z three consecutive uncached checks confirmed the exact backend and storefront identities.
