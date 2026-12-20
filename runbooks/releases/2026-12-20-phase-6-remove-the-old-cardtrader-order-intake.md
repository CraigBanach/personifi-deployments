# One-off release: phase 6: remove the old CardTrader order intake

CardTrader orders on the new core since 13 Dec; last week's Zero batch handled

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 6577ec908607d320833579691dd93dcb342f7feb (archive SHA-256 0d25c6c6a1869755a7e9e8d3a4e2f9b693ebc3dce65eb2d920b275bdb2886f6a); commits since the live backend:

- 6577ec90 Merge remote-tracking branch 'origin/main' into phase6-cardtrader-orders
- 52500fa0 Merge remote-tracking branch 'origin/main' into phase6-cardtrader-orders
- b271f6c7 Merge remote-tracking branch 'origin/main' into phase6-cardtrader-orders
- c23583cf Merge remote-tracking branch 'origin/main' into phase6-cardtrader-orders
- d333664f phase 6: drop the emptied CardTrader discovery block from the proof
- fc313273 phase 6: remove the old CardTrader order intake (merge after the orders switch)

## Exact-source validation

Home VM validation passed from 2026-12-20T01:24:42Z to 2026-12-20T01:37:39Z (13 min) with check plan proof=true, browser=functional. Phases: install 52s, source 251s, proof-standard-a 394s, backend-scripts 411s, proof-standard-b 421s, proof-recovery 442s, local-stack 473s, proof-inventory 0s. Backend units: 5740 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 596 passed exactly once (234 standard-a, 194 standard-b, 168 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261220T012401Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:501f7ff702824c22574056bd9ffeb8a555a58e715de8813de91287779bab6414
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:40325c77ac7fe8d178dcff59b3284a895905213f834842cea48ed9732c14bdd4 (995f6cc7fd54b2f88997682516ba9bdb7988e4bb), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-20T01:39:40Z; live verification pending.

## Verified completion

At 2026-12-20T01:42:09Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:501f7ff702824c22574056bd9ffeb8a555a58e715de8813de91287779bab6414, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-20T01:42:28Z three consecutive uncached checks confirmed the exact backend and storefront identities.
