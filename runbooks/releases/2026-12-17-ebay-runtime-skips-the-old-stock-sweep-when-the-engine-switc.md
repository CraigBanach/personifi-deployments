# One-off release: eBay runtime skips the old stock sweep when the engine switch cannot be read

A failed read let the old sweep write eBay quantities next to the new core

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source ccf787f718b6dd690d7354a21530be8c8877f8be (archive SHA-256 e4b3ce20ebf46870cb3f77d8c9f9fab88d4adf1710b7d467178f64bacec93829); commits since the live backend:

- ccf787f7 eBay runtime: skip the old stock sweep when the engine switch cannot be read
- 9291f586 docs: eBay creation fallback and old candidate pool checked for phase 6
- f28b1448 Collection buying: lower of eBay and Cardmarket, Magic singles 60/75/80 from £2

## Exact-source validation

Home VM validation passed from 2026-12-17T17:35:25Z to 2026-12-17T17:48:17Z (13 min) with check plan proof=true, browser=functional. Phases: install 60s, source 240s, proof-standard-a 392s, backend-scripts 416s, proof-standard-b 421s, proof-recovery 455s, local-stack 468s, proof-inventory 1s. Backend units: 5741 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T173445Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:b9f7940d42dfff4fff617b6719727051fbe5877754fae9a2231c70992cce2c7a
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:45a30d99e6ce0ef21a15cc4b549a23260f2af8b7438d533aaf8a13acfe62fcf3 (1674474551409044b5d0f0584f3f53fcd43d8499), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35 (f28b14482fa579d6207f0d3f8489792e833dca11). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T17:50:12Z; live verification pending.

## Verified completion

At 2026-12-17T17:52:32Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b9f7940d42dfff4fff617b6719727051fbe5877754fae9a2231c70992cce2c7a, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T17:53:01Z three consecutive uncached checks confirmed the exact backend and storefront identities.
