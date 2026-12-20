# One-off release: Pack names the postage the buyer paid for

No-service drafts all said Zero-batch tracked

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 661739158e119503713facac4ecb7ea574d5b793 (archive SHA-256 8845bf32449d1daef4fa2a88e37f09f8feffce637ef9e6fb7a11fdeea7dedb9e); commits since the live backend:

- 66173915 feat(click-and-drop): UK CardTrader orders take a postage rule when one fits

## Exact-source validation

Home VM validation passed from 2026-12-20T03:48:45Z to 2026-12-20T04:01:18Z (13 min) with check plan proof=true, browser=functional. Phases: install 52s, source 234s, proof-standard-a 385s, proof-recovery 405s, backend-scripts 414s, proof-standard-b 418s, local-stack 467s, proof-inventory 0s. Backend units: 5665 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 579 passed exactly once (232 standard-a, 194 standard-b, 153 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261220T034806Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:f2600674b90fa095a00ace3c309f61a0cd60d1ea0f290f6962537f4a65a1fa6c
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:14f1590a95aa5aeb8ef64ecb30c6eaa1314ce42cdce6d561422a5bb064e6766d (27a62b374d2be45ea3463c17e14100d11c6bd495), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-20T04:03:11Z; live verification pending.

## Verified completion

At 2026-12-20T04:04:51Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f2600674b90fa095a00ace3c309f61a0cd60d1ea0f290f6962537f4a65a1fa6c, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-20T04:05:29Z three consecutive uncached checks confirmed the exact backend and storefront identities.
