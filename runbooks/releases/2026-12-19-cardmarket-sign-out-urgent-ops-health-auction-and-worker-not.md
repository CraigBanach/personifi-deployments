# One-off release: Cardmarket sign-out urgent; ops-health auction and worker notes

A sign-out showed as a harmless bot check while Cardmarket over-showing grew

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 36d70388f00584a9659f3006cd20c5d153ff1a36 (archive SHA-256 32ec2571287433dc5ee1414c06798b9cd7ab16a4d85f059022db0bedca82b88c); commits since the live backend:

- 36d70388 test: never-wait cache timing bound tolerates a loaded Validate
- e03e68a6 Ops health: say when Cardmarket over-showing waits on an unhealthy worker
- 34e8adbd To-do: a Cardmarket sign-out is urgent even after a recent good read
- c5c54b5c Ops health: say when over-showing is a card an eBay auction just took
- cbe40253 For Claude run: find Cardmarket's refusal status in the next step too

## Exact-source validation

Home VM validation passed from 2026-12-19T19:38:39Z to 2026-12-19T19:51:38Z (13 min) with check plan proof=true, browser=functional. Phases: install 51s, source 248s, proof-standard-a 397s, proof-standard-b 419s, backend-scripts 422s, proof-recovery 461s, local-stack 479s, proof-inventory 0s. Backend units: 5784 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T193759Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:ba499d295930fc7b1ccdf5a2e6136e3ddb1c71550dead75b60137a8997d098b4
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ec07308886f0eb58c0c8fac856aa82e3287030a4844bba7fc6014c996d322842 (f202833c70dc3fa81fe8892acbd85cf8b5b81e71), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T19:53:39Z; live verification pending.

## Verified completion

At 2026-12-19T19:56:32Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ba499d295930fc7b1ccdf5a2e6136e3ddb1c71550dead75b60137a8997d098b4, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T19:56:58Z three consecutive uncached checks confirmed the exact backend and storefront identities.
