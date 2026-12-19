# One-off release: Auction stall names the real cause

Wording blamed marketplaces; it's the job

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 586cf3688da8f54acec36abd1b25b3694a3b9302 (archive SHA-256 5334af6c110bfe666b4af193308de0f98aca5df6ce3fa5c95abddc0b6dadbaec); commits since the live backend:

- 586cf368 Auction stall: name the real cause and route it to Claude

## Exact-source validation

Home VM validation passed from 2026-12-19T20:38:33Z to 2026-12-19T20:51:35Z (13 min) with check plan proof=true, browser=functional. Phases: install 60s, source 241s, proof-standard-a 398s, proof-standard-b 419s, backend-scripts 420s, proof-recovery 462s, local-stack 479s, proof-inventory 0s. Backend units: 5791 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T203752Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:da252599771a77e064ab2f3bc5312f6f858b7bfb6f781e851f708d1b42723597
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ad7f18024de9c8db4e7371741ac3fcfff400312ae7fa29f8b9097ad266f4392e (1415ac5246a9969ddb1cc6cf37d2778415fb1b5f), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T20:53:33Z; live verification pending.

## Verified completion

At 2026-12-19T20:55:27Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:da252599771a77e064ab2f3bc5312f6f858b7bfb6f781e851f708d1b42723597, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T20:55:49Z three consecutive uncached checks confirmed the exact backend and storefront identities.
