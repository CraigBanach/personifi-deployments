# One-off release: Unlinked-sale shelf reason says count

Subtract advice was wrong for 2 of 3 products

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 422f972856c887beb8726d7146bf4cd848d12f22 (archive SHA-256 f0571ca4ad9df052628c39aa5dd8fea8e0f4ea520ecdd5f2cde4c85ef302af9e); commits since the live backend:

- 422f9728 To-do: unlinked-sale shelf reason says count, not subtract

## Exact-source validation

Home VM validation passed from 2026-12-19T21:18:50Z to 2026-12-19T21:31:47Z (13 min) with check plan proof=true, browser=functional. Phases: install 51s, source 252s, proof-standard-a 389s, backend-scripts 408s, proof-standard-b 417s, proof-recovery 452s, local-stack 473s, proof-inventory 0s. Backend units: 5792 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T211809Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:3475af1802581521b0c83fa235f0129c2013faca2ddf52c5b8987f1724d63c53
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9bfe09a55ddfae6b35646aa359be5bd6a1e47caa89bb0b8e7c795820e965d7a9 (8fab4c2031074ebc6caa05f4fd62ec9ba78f9951), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T21:33:44Z; live verification pending.

## Verified completion

At 2026-12-19T21:35:54Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3475af1802581521b0c83fa235f0129c2013faca2ddf52c5b8987f1724d63c53, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T21:36:32Z three consecutive uncached checks confirmed the exact backend and storefront identities.
