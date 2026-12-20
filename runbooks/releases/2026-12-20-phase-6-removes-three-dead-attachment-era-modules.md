# One-off release: Phase 6 removes three dead attachment-era modules

Owner 20 Dec: do the dead-module cleanup; full unit suite passed on ffecdead

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source ffecdead98a50d8c003b0609d4e7c18703600710 (archive SHA-256 7675fef9c45d268f41ada3d85ce46d192a64c210f8a013a476ad0d0136462836); commits since the live backend:

- ffecdead phase 6: remove three dead attachment-era modules

## Exact-source validation

Home VM validation passed from 2026-12-20T13:42:33Z to 2026-12-20T13:55:18Z (13 min) with check plan proof=true, browser=functional. Phases: install 50s, source 240s, proof-standard-a 388s, proof-recovery 401s, backend-scripts 411s, proof-standard-b 418s, local-stack 474s, proof-inventory 0s. Backend units: 5621 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261220T134151Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:22873318f07b28ebfe2a72e8291b059191a671933389aec880268c0ee254cb38
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:86fad95b4a7b9f5d4480ad30cab91807c2e6bb41dde13cb87e8660505d9cbe41 (1085d4adf5dd61a356817914f6b7d9dd6dbba9cb), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-20T13:57:32Z; live verification pending.

## Verified completion

At 2026-12-20T13:59:43Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:22873318f07b28ebfe2a72e8291b059191a671933389aec880268c0ee254cb38, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-20T14:00:20Z three consecutive uncached checks confirmed the exact backend and storefront identities.
