# One-off release: To-do: Cardmarket printings choice explained; For Claude prompt on Cardmarket refusals

Owner could not tell V1/V2/V3 energies apart; daily job misread Cardmarket refusals

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source ddc274c9ecc28a3d094ebad87d80ea531d83b5dc (archive SHA-256 641b80b94ad113ce0376cddc3b509b9a1770756e0040abf76bf27304d3c8a068); commits since the live backend:

- ddc274c9 To-do Cardmarket pick: explain a choice between printings of one card
- 216a845b For Claude lane prompt: Cardmarket refusals in listed sets and their HTTP status

## Exact-source validation

Home VM validation passed from 2026-12-19T14:29:37Z to 2026-12-19T14:43:25Z (14 min) with check plan proof=true, browser=functional. Phases: install 50s, source 257s, proof-standard-a 432s, backend-scripts 454s, proof-standard-b 460s, proof-recovery 501s, local-stack 521s, proof-inventory 0s. Backend units: 5774 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T142859Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:3c3a83851af9c43a397e6bbd8b8722f4191a249b2b87bc85b54d1778d1a35e19
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:d679de7b85310a30afad14e81f8e8919170152ebed5d071804e73d84f3521052 (b15d05de35204bac624a874bac548d40787d2840), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T14:45:36Z; live verification pending.

## Verified completion

At 2026-12-19T14:47:25Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3c3a83851af9c43a397e6bbd8b8722f4191a249b2b87bc85b54d1778d1a35e19, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T14:47:54Z three consecutive uncached checks confirmed the exact backend and storefront identities.
