# One-off release: Stale Cardmarket worker revoke; faster To-do

Old worker token still valid; To-do took 7 s

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 1c14fcdab51a93f57415c8c2e193c3411d4e841a (archive SHA-256 c4e3ecaebe522db754b5f879c77abf91fbdd1e46c58e3d9f4d0263a4dde85612); commits since the live backend:

- 1c14fcda test: To-do now has 48 sources (Cardmarket stale workers)
- da6d9d3c perf: To-do shelf check aggregates once instead of per product
- 69f1ceb9 To-do: offer to revoke a Cardmarket worker that stopped checking in

## Exact-source validation

Home VM validation passed from 2026-12-19T23:32:09Z to 2026-12-19T23:44:59Z (13 min) with check plan proof=true, browser=functional. Phases: install 50s, source 249s, proof-standard-a 385s, backend-scripts 409s, proof-standard-b 420s, proof-recovery 453s, local-stack 468s, proof-inventory 1s. Backend units: 5801 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T233127Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:89716897589fbe65e4264f03551725c24bb3ebbba7037e98ce19e398f1afacaf
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:8c576e8dd881728735bf31c3dfbe6aa696771d355b266d73462e026e5eecff59 (e5343de2dc3479a56fbff1ac404884605f1c917f), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T23:47:01Z; live verification pending.

## Verified completion

At 2026-12-19T23:48:54Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:89716897589fbe65e4264f03551725c24bb3ebbba7037e98ce19e398f1afacaf, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T23:49:19Z three consecutive uncached checks confirmed the exact backend and storefront identities.
