# One-off release: Record bin saves; shelf causes after the last save

Couldn't tell if a bin was hand-corrected

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 101f1b408419cf21830db9650ee701c10338a954 (archive SHA-256 a9329385cf2b1b3cf8172f75aea64dd3a954d38acc98fa2a2196e1a7c88c1e8b); commits since the live backend:

- 101f1b40 To-do: shelf differences name only causes after the last bin save
- 2449923d Record product-page bin saves with stock before and after

## Exact-source validation

Home VM validation passed from 2026-12-19T21:57:53Z to 2026-12-19T22:10:42Z (13 min) with check plan proof=true, browser=functional. Phases: install 54s, source 244s, proof-standard-a 396s, backend-scripts 413s, proof-standard-b 414s, proof-recovery 450s, local-stack 471s, proof-inventory 0s. Backend units: 5796 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T215712Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:62c98554e380472075814173376f70f4b681f14b7b1355b6057ccf4d53545cc6
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e0faed3a232aa337b8f8aee01127907a2fa36be047ed38ae2396c9cfe288ad49 (debf7b26f772dc473485caf77d8e2bde4ef51af6), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T22:12:46Z; live verification pending.

## Verified completion

At 2026-12-19T22:14:47Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:62c98554e380472075814173376f70f4b681f14b7b1355b6057ccf4d53545cc6, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T22:15:03Z three consecutive uncached checks confirmed the exact backend and storefront identities.
