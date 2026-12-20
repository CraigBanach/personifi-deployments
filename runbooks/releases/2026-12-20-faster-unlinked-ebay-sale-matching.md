# One-off release: Faster unlinked eBay sale matching

Same matcher re-normalised titles per line

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 995f6cc7fd54b2f88997682516ba9bdb7988e4bb (archive SHA-256 eefe6c614f7a9d1eca37190a136db4fd992b55fcfb3714bc19c85ec84a70077d); commits since the live backend:

- 995f6cc7 perf: unlinked eBay sale matching works out product words once

## Exact-source validation

Home VM validation passed from 2026-12-20T00:39:13Z to 2026-12-20T00:51:58Z (13 min) with check plan proof=true, browser=functional. Phases: install 50s, source 244s, proof-standard-a 390s, backend-scripts 414s, proof-standard-b 419s, proof-recovery 452s, local-stack 469s, proof-inventory 1s. Backend units: 5803 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261220T003831Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:40325c77ac7fe8d178dcff59b3284a895905213f834842cea48ed9732c14bdd4
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:eb48febf7b71ea9a69992fb898014f2029ee6fac0562ca196f6007c5211a27f8 (7bcec9282a11a87ef8dcfa8fb74f83ee0f36aab2), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-20T00:54:06Z; live verification pending.

## Verified completion

At 2026-12-20T00:56:32Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:40325c77ac7fe8d178dcff59b3284a895905213f834842cea48ed9732c14bdd4, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-20T00:56:54Z three consecutive uncached checks confirmed the exact backend and storefront identities.
