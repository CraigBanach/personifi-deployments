# One-off release: For Claude lane: what became of the last report

The daily run could not tell whether items were settled or moved

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source bee67672bd2bb3bb3023816e809288d174b7d565 (archive SHA-256 f03be28b21d26c69f8fdb184befb7f27115d700dac9921312dbaa63096442127); commits since the live backend:

- bee67672 For Claude lane: type the since-last-run list
- 5847a4d9 For Claude lane: say what became of the last report's items

## Exact-source validation

Home VM validation passed from 2026-12-19T16:33:07Z to 2026-12-19T16:47:44Z (15 min) with check plan proof=true, browser=functional. Phases: install 51s, source 273s, proof-standard-a 457s, backend-scripts 477s, proof-standard-b 496s, proof-recovery 525s, local-stack 553s, proof-inventory 0s. Backend units: 5779 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T163226Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:d1a65104733dfcb9d84ea079892dcaf3283706628a56e094dbb7a3ec3baed797
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:07c54b1191ebd642781bed50f81081b5029ef62b21d0b57c5b81d1e3fbaa9b02 (7bdb903f4a60d5ada602cbed382b3c07a2746683), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T16:49:32Z; live verification pending.

## Verified completion

At 2026-12-19T16:51:55Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:d1a65104733dfcb9d84ea079892dcaf3283706628a56e094dbb7a3ec3baed797, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T16:52:20Z three consecutive uncached checks confirmed the exact backend and storefront identities.
