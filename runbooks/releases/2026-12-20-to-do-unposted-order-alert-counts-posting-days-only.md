# One-off release: To-do unposted-order alert counts posting days only

Owner 20 Dec: Friday orders are posted on Monday, stop emailing 2-day-old weekend orders

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 1085d4adf5dd61a356817914f6b7d9dd6dbba9cb (archive SHA-256 3ddb4af4ace4f6c0a58c6e0f41a1c8749f8f706566ddd2795f8f3ed7b1bcedab); commits since the live backend:

- 1085d4ad To-do: unposted-order alert counts posting days only

## Exact-source validation

Home VM validation passed from 2026-12-20T13:03:32Z to 2026-12-20T13:16:23Z (13 min) with check plan proof=true, browser=functional. Phases: install 53s, source 246s, proof-standard-a 386s, proof-recovery 407s, backend-scripts 417s, proof-standard-b 422s, local-stack 471s, proof-inventory 0s. Backend units: 5655 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 579 passed exactly once (232 standard-a, 194 standard-b, 153 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261220T130250Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:86fad95b4a7b9f5d4480ad30cab91807c2e6bb41dde13cb87e8660505d9cbe41
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:24bd4192762a4d3b861beebc34e3ebbb8f1332bf43645856dc1a9874f3826d6a (913663c214a3fb57918900b499eb3f01545d534f), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-20T13:18:34Z; live verification pending.

## Verified completion

At 2026-12-20T13:20:41Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:86fad95b4a7b9f5d4480ad30cab91807c2e6bb41dde13cb87e8660505d9cbe41, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-20T13:21:23Z three consecutive uncached checks confirmed the exact backend and storefront identities.
