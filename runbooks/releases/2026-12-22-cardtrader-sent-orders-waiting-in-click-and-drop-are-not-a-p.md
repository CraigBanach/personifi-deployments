# One-off release: CardTrader sent orders waiting in Click and Drop are not a problem

CardTrader 44236270 (#382) raised an urgent never posted alert after a manual Click and Drop label; posting it in Medusa now clears the alert.

Owner approval: "Yes (owner, 22 Dec, asked: run Validate and release 9e39d057 to production now?)". Exact main source 9e39d0573253ef06d4af8edd27df6913024c4471 (archive SHA-256 cb7c97da5d58971d191d4f2c63c17c071b9a999f1399d95bd67c78377738e480); commits since the live backend:

- 9e39d057 Marketplace orders marked sent while their label waits in Click & Drop are not a problem

## Exact-source validation

Home VM validation passed from 2026-12-22T15:27:35Z to 2026-12-22T15:40:26Z (13 min) with check plan proof=true, browser=functional. Phases: install 52s, source 242s, proof-standard-a 388s, proof-recovery 409s, backend-scripts 414s, proof-standard-b 425s, local-stack 476s, proof-inventory 0s. Backend units: 5623 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261222T152654Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:e5671eafae5a17ad65bf5a1e360aa652e7ac4e8eac4939d43eb1653a1df338a1
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:22873318f07b28ebfe2a72e8291b059191a671933389aec880268c0ee254cb38 (ffecdead98a50d8c003b0609d4e7c18703600710), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-22T15:42:42Z; live verification pending.

## Verified completion

At 2026-12-22T15:45:05Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e5671eafae5a17ad65bf5a1e360aa652e7ac4e8eac4939d43eb1653a1df338a1, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-22T15:45:32Z three consecutive uncached checks confirmed the exact backend and storefront identities.
