# One-off release: Stock locations: drifted bins can be corrected after marketplace picks ship

Avatar Play Booster bins could not be saved, blocking a delivery

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 7c15cbab4cf113c9d65b4c679a6ccdcc28d1a2f6 (archive SHA-256 3a97a3f60e1daa2dcc8fa108c490b29db9e178dafe6f08c71e2ed6802f4ff3e9); commits since the live backend:

- 7c15cbab To-do: no Relist item for a card that is in a free eBay auction
- 0d36e564 Stock locations: correct drifted bins once every marketplace pick has shipped

## Exact-source validation

Home VM validation passed from 2026-12-19T14:49:49Z to 2026-12-19T15:03:56Z (14 min) with check plan proof=true, browser=functional. Phases: install 53s, source 262s, proof-standard-a 434s, backend-scripts 454s, proof-standard-b 473s, proof-recovery 503s, local-stack 532s, proof-inventory 0s. Backend units: 5775 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T144906Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:ad7c9185f9a853c4ee90fafd53b8a3e79db03f577ac5dbe75635094d91669be9
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3c3a83851af9c43a397e6bbd8b8722f4191a249b2b87bc85b54d1778d1a35e19 (ddc274c9ecc28a3d094ebad87d80ea531d83b5dc), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T15:06:18Z; live verification pending.

## Verified completion

At 2026-12-19T15:07:46Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ad7c9185f9a853c4ee90fafd53b8a3e79db03f577ac5dbe75635094d91669be9, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T15:08:06Z three consecutive uncached checks confirmed the exact backend and storefront identities.
