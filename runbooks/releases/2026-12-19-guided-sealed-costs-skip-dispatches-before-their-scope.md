# One-off release: Guided sealed costs skip dispatches before their scope

Five pre-scope dispatches were retried and logged every minute

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 9603f0433bf9142896105f2d8ff74fdbef2f3119 (archive SHA-256 e3b4a39c6ce61744f358343d8a373acf03dc1ab0173a6d31c13098a81252a243); commits since the live backend:

- 9603f043 Guided sealed costs: skip dispatches shipped before their scope began

## Exact-source validation

Home VM validation passed from 2026-12-19T16:59:09Z to 2026-12-19T17:13:54Z (15 min) with check plan proof=true, browser=functional. Phases: install 51s, source 275s, proof-standard-a 456s, backend-scripts 478s, proof-standard-b 486s, proof-recovery 522s, local-stack 557s, proof-inventory 0s. Backend units: 5779 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T165829Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:afa34aa9475ea590c45c914a8c04b077485a9eb6d6787703c0c33b34b147535d
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:d1a65104733dfcb9d84ea079892dcaf3283706628a56e094dbb7a3ec3baed797 (bee67672bd2bb3bb3023816e809288d174b7d565), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T17:16:07Z; live verification pending.

## Verified completion

At 2026-12-19T17:19:44Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:afa34aa9475ea590c45c914a8c04b077485a9eb6d6787703c0c33b34b147535d, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T17:20:28Z three consecutive uncached checks confirmed the exact backend and storefront identities.
