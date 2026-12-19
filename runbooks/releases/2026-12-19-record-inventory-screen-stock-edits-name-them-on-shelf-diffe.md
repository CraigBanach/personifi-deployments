# One-off release: Record inventory-screen stock edits; name them on shelf differences

Unexplained bin differences had no record

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source debf7b26f772dc473485caf77d8e2bde4ef51af6 (archive SHA-256 406c46ded564c5ac7c699bded6a1069b276e753d571754179bcd34c39d967516); commits since the live backend:

- debf7b26 Record stock set on Medusa's inventory screen; name it on shelf differences

## Exact-source validation

Home VM validation passed from 2026-12-19T21:38:24Z to 2026-12-19T21:51:16Z (13 min) with check plan proof=true, browser=functional. Phases: install 54s, source 248s, proof-standard-a 389s, backend-scripts 414s, proof-standard-b 415s, proof-recovery 450s, local-stack 469s, proof-inventory 0s. Backend units: 5794 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T213743Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:e0faed3a232aa337b8f8aee01127907a2fa36be047ed38ae2396c9cfe288ad49
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3475af1802581521b0c83fa235f0129c2013faca2ddf52c5b8987f1724d63c53 (422f972856c887beb8726d7146bf4cd848d12f22), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T21:53:20Z; live verification pending.

## Verified completion

At 2026-12-19T21:55:36Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e0faed3a232aa337b8f8aee01127907a2fa36be047ed38ae2396c9cfe288ad49, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T21:56:09Z three consecutive uncached checks confirmed the exact backend and storefront identities.
