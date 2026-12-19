# One-off release: eBay auctions stuck before going live: health + To-do

A held auction waits silently on other marketplaces

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 1415ac5246a9969ddb1cc6cf37d2778415fb1b5f (archive SHA-256 e810df89cc8befc66feb506b12d31b5bcf10964e215f9ca935f6b8b5c0fa8f73); commits since the live backend:

- 1415ac52 To-do: name eBay auctions held past their start
- c81078a5 Ops health: eBay auctions stuck before going live count as stalled

## Exact-source validation

Home VM validation passed from 2026-12-19T20:18:51Z to 2026-12-19T20:31:34Z (13 min) with check plan proof=true, browser=functional. Phases: install 51s, source 243s, proof-standard-a 386s, backend-scripts 409s, proof-standard-b 411s, proof-recovery 448s, local-stack 468s, proof-inventory 0s. Backend units: 5791 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T201811Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:ad7f18024de9c8db4e7371741ac3fcfff400312ae7fa29f8b9097ad266f4392e
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:009ab8afbf1d65ffc1ff9b55eccbbc295a8710e738426f68c6a8f618a2eb83d2 (f5e45f80d5f52e14b1f4bf656232d543be363995), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T20:33:49Z; live verification pending.

## Verified completion

At 2026-12-19T20:36:02Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ad7f18024de9c8db4e7371741ac3fcfff400312ae7fa29f8b9097ad266f4392e, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T20:36:38Z three consecutive uncached checks confirmed the exact backend and storefront identities.
