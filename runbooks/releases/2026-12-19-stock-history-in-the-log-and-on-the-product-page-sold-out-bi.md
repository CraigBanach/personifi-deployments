# One-off release: Stock history in the log and on the product page; sold-out bins listed once

Owner can't trace bin differences

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source f2e6cbcbc329549c1bb1a5b781d1e8083f6d8b81 (archive SHA-256 36960a455a8764b9f3e04832bdbf5c5abed7573d51edc4231cfc2223521381e0); commits since the live backend:

- f2e6cbcb test: multichannel proof expects the bins GET's stock history
- ea64a94b To-do: sold-out products with a bin are listed once, in their group
- a0140c8f Product page: Stock locations shows the product's recent stock changes
- 7d602983 Stock edits and bin saves name the product and show in the activity log

## Exact-source validation

Home VM validation passed from 2026-12-19T22:32:32Z to 2026-12-19T22:45:38Z (13 min) with check plan proof=true, browser=functional. Phases: install 55s, source 251s, proof-standard-a 396s, backend-scripts 418s, proof-standard-b 423s, proof-recovery 458s, local-stack 478s, proof-inventory 0s. Backend units: 5797 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T223151Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:84e5310ac2b133cfa07b118a8e4673aa9962c570ba385cc2996a884c58631d7b
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:62c98554e380472075814173376f70f4b681f14b7b1355b6057ccf4d53545cc6 (101f1b408419cf21830db9650ee701c10338a954), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T22:47:25Z; live verification pending.

## Verified completion

At 2026-12-19T22:49:53Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:84e5310ac2b133cfa07b118a8e4673aa9962c570ba385cc2996a884c58631d7b, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T22:50:13Z three consecutive uncached checks confirmed the exact backend and storefront identities.
