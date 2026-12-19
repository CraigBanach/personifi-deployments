# One-off release: Picked then cancelled orders no longer block bin saves and restocks

Penny 239/198 could not be saved after eBay #348 was cancelled post-pick

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source ffd0148d0c3b77ee317bed93cc06b02218f755dc (archive SHA-256 3217a8d5f31db31c0e1ba6f272b902a4ad6eaf2953eee05dba95a222c1b53f0a); commits since the live backend:

- ffd0148d To-do shelf bins: name an order that was picked and then cancelled
- c4624556 Picked obligations: a picked order that was cancelled owes nothing

## Exact-source validation

Home VM validation passed from 2026-12-19T15:47:57Z to 2026-12-19T16:02:42Z (15 min) with check plan proof=true, browser=functional. Phases: install 53s, source 281s, proof-standard-a 464s, backend-scripts 480s, proof-standard-b 494s, proof-recovery 527s, local-stack 548s, proof-inventory 1s. Backend units: 5777 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T154715Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:7a6e6068d6f042694c23830bed321409855bcb00391e58eaf0c6d3287e775d52
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ff4e360c4f95aed36fa2787060d5f4a1e36a38843bab9652493e66fd34336808 (a1a6d04dd8b684e97b2c0903b1ebc43f43c42bb4), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T16:04:56Z; live verification pending.

## Verified completion

At 2026-12-19T16:08:28Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7a6e6068d6f042694c23830bed321409855bcb00391e58eaf0c6d3287e775d52, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T16:08:46Z three consecutive uncached checks confirmed the exact backend and storefront identities.
