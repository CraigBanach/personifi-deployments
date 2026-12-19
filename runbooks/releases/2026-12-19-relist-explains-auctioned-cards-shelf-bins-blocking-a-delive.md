# One-off release: Relist explains auctioned cards; shelf bins blocking a delivery rank as review

Owner pressed Relist on an auctioned card; a drifted product blocked a delivery unnoticed

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source a1a6d04dd8b684e97b2c0903b1ebc43f43c42bb4 (archive SHA-256 608ffb3921a79c443e00f76333255d8fcb96bb05333678e6c6c510ad54006c8a); commits since the live backend:

- a1a6d04d test: legacy relist mock answers the auction check with no auction
- 925d717e To-do: shelf bins that block a sealed delivery rank as review and say so
- ff3dbaef Relist on eBay: say when the card is in a free auction

## Exact-source validation

Home VM validation passed from 2026-12-19T15:27:02Z to 2026-12-19T15:41:30Z (14 min) with check plan proof=true, browser=functional. Phases: install 49s, source 273s, proof-standard-a 447s, backend-scripts 465s, proof-standard-b 484s, proof-recovery 521s, local-stack 544s, proof-inventory 0s. Backend units: 5776 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T152622Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:ff4e360c4f95aed36fa2787060d5f4a1e36a38843bab9652493e66fd34336808
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ad7c9185f9a853c4ee90fafd53b8a3e79db03f577ac5dbe75635094d91669be9 (7c15cbab4cf113c9d65b4c679a6ccdcc28d1a2f6), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T15:43:30Z; live verification pending.

## Verified completion

At 2026-12-19T15:45:55Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ff4e360c4f95aed36fa2787060d5f4a1e36a38843bab9652493e66fd34336808, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T15:46:19Z three consecutive uncached checks confirmed the exact backend and storefront identities.
