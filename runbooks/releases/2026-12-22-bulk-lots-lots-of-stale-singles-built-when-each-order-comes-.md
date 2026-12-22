# One-off release: Bulk lots: lots of stale singles built when each order comes in

Owner wants an easy way to sell bulk lots; cards are chosen and held automatically when a lot order arrives

Owner approval: "Owner 22 Dec: Yes (promote release 77127b9e: bulk lots)". Exact main source 77127b9e80b7ed61d681528876ff1725b0a3498e (archive SHA-256 78a00fa30aec6dbb89fac426cf957c33d1a247f2835b05e8f404c3b42280c6d8); commits since the live backend:

- 77127b9e fix(bulk-lots): type errors and an existing admin icon
- 01ebd3e0 feat(bulk-lots): lots of stale singles built when each order comes in

## Exact-source validation

Home VM validation passed from 2026-12-22T23:38:52Z to 2026-12-22T23:51:50Z (13 min) with check plan proof=true, browser=functional. Phases: install 60s, source 241s, proof-standard-a 386s, proof-recovery 404s, backend-scripts 415s, proof-standard-b 419s, local-stack 474s, proof-inventory 0s. Backend units: 5697 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261222T233809Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:a59d445e78a27f732476b7345c419fd1f864be3bf65d821703def0e75ec3ddd5
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:95f40a14b9454db838fb1357c324ac675873a98498f8fafae4324ba9374f3ee1 (a6dba2e6f690453485f28ce4d5b85e45013ed37c), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261222230000BulkLotAllocations.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-22T23:55:12Z; live verification pending.

## Verified completion

At 2026-12-22T23:57:32Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:a59d445e78a27f732476b7345c419fd1f864be3bf65d821703def0e75ec3ddd5, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-22T23:58:04Z three consecutive uncached checks confirmed the exact backend and storefront identities.
