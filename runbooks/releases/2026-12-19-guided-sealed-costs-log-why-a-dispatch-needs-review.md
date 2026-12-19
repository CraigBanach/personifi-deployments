# One-off release: Guided sealed costs log why a dispatch needs review

The warning hid its reason

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 748c70114610a2630b376e302faa6cc1209ccbe0 (archive SHA-256 8df594ecaa7c6e5741713ea5d1d4f3cc2d7d03c69aea01cd8f4f4cf97ccd9380); commits since the live backend:

- 748c7011 test: the For Claude read returns what became of the last report's items
- ad7b42f0 Guided sealed costs: say why a dispatch needs review in the log

## Exact-source validation

Home VM validation passed from 2026-12-19T17:22:06Z to 2026-12-19T17:36:41Z (15 min) with check plan proof=true, browser=functional. Phases: install 52s, source 275s, proof-standard-a 454s, backend-scripts 474s, proof-standard-b 489s, proof-recovery 524s, local-stack 548s, proof-inventory 0s. Backend units: 5780 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T172127Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:37d16fd210c448b002a06d65f7eb3b26f4a3bd61379b7529b006126df30467f9
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:afa34aa9475ea590c45c914a8c04b077485a9eb6d6787703c0c33b34b147535d (9603f0433bf9142896105f2d8ff74fdbef2f3119), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T17:38:33Z; live verification pending.

## Verified completion

At 2026-12-19T17:40:51Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:37d16fd210c448b002a06d65f7eb3b26f4a3bd61379b7529b006126df30467f9, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T17:41:21Z three consecutive uncached checks confirmed the exact backend and storefront identities.
