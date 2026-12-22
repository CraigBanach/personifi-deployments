# One-off release: CardBid listings via drafts with our SKU

Read on the signed-in CardBid account 22 Dec: the catalogue shows only default printings, so listings are made as drafts like cardbid.com does, carry our variant id as SKU, and orders map by listing or SKU. Channel stays off.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source fc655f255e1565a98f63f5abd70f6875a6a278d7 (archive SHA-256 ba01eb2cb47093402d362d1ce075dc44cbf0ba10f6d87bf568d3161db17a05dc); commits since the live backend:

- fc655f25 feat(cardbid): list via drafts with our SKU, as cardbid.com's own page does

## Exact-source validation

Home VM validation passed from 2026-12-22T16:57:35Z to 2026-12-22T17:10:12Z (13 min) with check plan proof=true, browser=functional. Phases: install 51s, source 234s, proof-standard-a 384s, proof-recovery 396s, backend-scripts 413s, proof-standard-b 414s, local-stack 471s, proof-inventory 0s. Backend units: 5659 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261222T165652Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:ea9d24f5d4770eeeda2b37de676c19938b18e1c6a1cc3f05ebb515b370528560
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:dbc3bf9e1b3c7a7907c995f9bb7de501e4864acacfb10310c9246ca8e65bc853 (7b3f1e28d9169574ce3fa1917b93a197d54a7006), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-22T17:12:27Z; live verification pending.

## Verified completion

At 2026-12-22T17:14:42Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ea9d24f5d4770eeeda2b37de676c19938b18e1c6a1cc3f05ebb515b370528560, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-22T17:15:16Z three consecutive uncached checks confirmed the exact backend and storefront identities.
