# One-off release: Shelf differences with no cause say so

Six items read as if a cause were missing

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source e5343de2dc3479a56fbff1ac404884605f1c917f (archive SHA-256 b0966ce922e931251407936e97eba7f4146c0a990ca45f55ee7c48c7d10f3c6f); commits since the live backend:

- e5343de2 To-do: unmatched eBay renewals say when the first one renews
- a5cdd438 To-do: a shelf difference with no recorded cause says so

## Exact-source validation

Home VM validation passed from 2026-12-19T23:10:59Z to 2026-12-19T23:23:53Z (13 min) with check plan proof=true, browser=functional. Phases: install 49s, source 248s, proof-standard-a 390s, proof-standard-b 413s, backend-scripts 417s, proof-recovery 451s, local-stack 477s, proof-inventory 0s. Backend units: 5800 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T231018Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:8c576e8dd881728735bf31c3dfbe6aa696771d355b266d73462e026e5eecff59
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:33d2715bb237b37330a8e5780d1a02ddc9619682140b637aeb0398cd7008c1df (190444cbcd1bfb34fbc7adb97065486c4299c375), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T23:25:53Z; live verification pending.

## Verified completion

At 2026-12-19T23:28:31Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:8c576e8dd881728735bf31c3dfbe6aa696771d355b266d73462e026e5eecff59, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T23:29:13Z three consecutive uncached checks confirmed the exact backend and storefront identities.
