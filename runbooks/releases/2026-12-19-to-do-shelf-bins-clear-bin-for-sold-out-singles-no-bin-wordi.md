# One-off release: To-do shelf bins: Clear bin for sold-out singles, no-bin wording

Nine sold singles still showed 1 in a bin; unbinned stock got generic steps

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 7bdb903f4a60d5ada602cbed382b3c07a2746683 (archive SHA-256 68b8579525c1fbd1d7ed25007e9f0b8e2563cca6bc31b12ca9a464869d4a62a5); commits since the live backend:

- 7bdb903f To-do shelf bins: say when stock has no bin at all and how to add one
- 79b2f44c To-do shelf bins: one-click Clear bin for a sold-out single still in a bin

## Exact-source validation

Home VM validation passed from 2026-12-19T16:11:23Z to 2026-12-19T16:26:02Z (15 min) with check plan proof=true, browser=functional. Phases: install 52s, source 276s, proof-standard-a 455s, backend-scripts 475s, proof-standard-b 487s, proof-recovery 530s, local-stack 550s, proof-inventory 0s. Backend units: 5777 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T161043Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:07c54b1191ebd642781bed50f81081b5029ef62b21d0b57c5b81d1e3fbaa9b02
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7a6e6068d6f042694c23830bed321409855bcb00391e58eaf0c6d3287e775d52 (ffd0148d0c3b77ee317bed93cc06b02218f755dc), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T16:27:52Z; live verification pending.

## Verified completion

At 2026-12-19T16:29:42Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:07c54b1191ebd642781bed50f81081b5029ef62b21d0b57c5b81d1e3fbaa9b02, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T16:30:10Z three consecutive uncached checks confirmed the exact backend and storefront identities.
