# One-off release: phase 6: Click and Drop drops the old attached CardTrader readers

Attached orders all settled 13 Dec; full suite 5650 passed

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 913663c214a3fb57918900b499eb3f01545d534f (archive SHA-256 4a634c38db7f1a4330706ee8e5814a3ae9b6558dd40e6f9f3fa1e97e83674ad5); commits since the live backend:

- 913663c2 phase 6: Click & Drop drops the old attached-CardTrader-order readers

## Exact-source validation

Home VM validation passed from 2026-12-20T06:13:22Z to 2026-12-20T06:25:54Z (13 min) with check plan proof=true, browser=functional. Phases: install 51s, source 235s, proof-standard-a 376s, proof-recovery 401s, backend-scripts 407s, proof-standard-b 416s, local-stack 466s, proof-inventory 0s. Backend units: 5650 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 579 passed exactly once (232 standard-a, 194 standard-b, 153 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261220T061239Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:24bd4192762a4d3b861beebc34e3ebbb8f1332bf43645856dc1a9874f3826d6a
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:466e164a29423f78708b6b61f38270bcae80631720962e8aeb151fa24bcb9b57 (99ca3a1b7e01ba1812f95f5901ea00101d0e4dcb), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-20T06:27:46Z; live verification pending.

## Verified completion

At 2026-12-20T06:29:46Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:24bd4192762a4d3b861beebc34e3ebbb8f1332bf43645856dc1a9874f3826d6a, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-20T06:30:04Z three consecutive uncached checks confirmed the exact backend and storefront identities.
