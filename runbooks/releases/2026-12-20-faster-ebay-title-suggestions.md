# One-off release: Faster eBay title suggestions

Suggestion matching was the To-do's slowest source

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 7bcec9282a11a87ef8dcfa8fb74f83ee0f36aab2 (archive SHA-256 d75db36762c68526aa55c549e4f9414d3982dd20d1bc7bac13b49eba04beed7a); commits since the live backend:

- 7bcec928 perf: eBay title suggestions work out each product's words once

## Exact-source validation

Home VM validation passed from 2026-12-20T00:20:24Z to 2026-12-20T00:33:08Z (13 min) with check plan proof=true, browser=functional. Phases: install 51s, source 243s, proof-standard-a 393s, backend-scripts 417s, proof-standard-b 417s, proof-recovery 453s, local-stack 469s, proof-inventory 0s. Backend units: 5802 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261220T001941Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:eb48febf7b71ea9a69992fb898014f2029ee6fac0562ca196f6007c5211a27f8
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fde1ca18cb7ad674c5a0c4190ac52e1e236e5db6d673bb287c5969f57e1d8301 (090edfa264e8ed9c5673e6ee1a923936182c3f91), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-20T00:35:16Z; live verification pending.

## Verified completion

At 2026-12-20T00:37:16Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:eb48febf7b71ea9a69992fb898014f2029ee6fac0562ca196f6007c5211a27f8, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-20T00:37:33Z three consecutive uncached checks confirmed the exact backend and storefront identities.
