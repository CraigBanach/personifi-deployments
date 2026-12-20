# One-off release: To-do sources timed; slow ones go to Claude

A 4 s query hid in the To-do unnoticed

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 090edfa264e8ed9c5673e6ee1a923936182c3f91 (archive SHA-256 278e60b8b6b818c9d5ead4fd1411eb4e7d2c966add7d3e7f215c23d02d085276); commits since the live backend:

- 090edfa2 To-do: time each source and tell Claude when one is slow

## Exact-source validation

Home VM validation passed from 2026-12-19T23:51:09Z to 2026-12-20T00:04:00Z (13 min) with check plan proof=true, browser=functional. Phases: install 53s, source 249s, proof-standard-a 383s, proof-standard-b 409s, backend-scripts 411s, proof-recovery 448s, local-stack 467s, proof-inventory 0s. Backend units: 5802 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T235027Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:fde1ca18cb7ad674c5a0c4190ac52e1e236e5db6d673bb287c5969f57e1d8301
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:89716897589fbe65e4264f03551725c24bb3ebbba7037e98ce19e398f1afacaf (1c14fcdab51a93f57415c8c2e193c3411d4e841a), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-20T00:06:02Z; live verification pending.

## Verified completion

At 2026-12-20T00:07:51Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fde1ca18cb7ad674c5a0c4190ac52e1e236e5db6d673bb287c5969f57e1d8301, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-20T00:08:20Z three consecutive uncached checks confirmed the exact backend and storefront identities.
