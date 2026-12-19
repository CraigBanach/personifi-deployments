# One-off release: Unclaimed-reads stall check; Clear all bins

Signed-out worker left health quiet; ten bins needed ten presses

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source f5e45f80d5f52e14b1f4bf656232d543be363995 (archive SHA-256 3c2664e8087d36f4f231103e5f3b29ddb52d51364c177dd9dc8ed22cbc0faa6f); commits since the live backend:

- f5e45f80 test: failed-reads fixture no longer answers the unclaimed-reads query
- f751bb08 To-do: clear-all bins item says products, not singles
- 2c8742fe To-do: one press clears every sold-out single's bin
- 871af016 Ops health: order reads no worker has picked up count as stalled

## Exact-source validation

Home VM validation passed from 2026-12-19T19:59:55Z to 2026-12-19T20:12:46Z (13 min) with check plan proof=true, browser=functional. Phases: install 53s, source 246s, proof-standard-a 391s, backend-scripts 415s, proof-standard-b 417s, proof-recovery 453s, local-stack 470s, proof-inventory 1s. Backend units: 5789 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T195915Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:009ab8afbf1d65ffc1ff9b55eccbbc295a8710e738426f68c6a8f618a2eb83d2
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ba499d295930fc7b1ccdf5a2e6136e3ddb1c71550dead75b60137a8997d098b4 (36d70388f00584a9659f3006cd20c5d153ff1a36), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T20:14:50Z; live verification pending.

## Verified completion

At 2026-12-19T20:16:44Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:009ab8afbf1d65ffc1ff9b55eccbbc295a8710e738426f68c6a8f618a2eb83d2, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T20:17:08Z three consecutive uncached checks confirmed the exact backend and storefront identities.
