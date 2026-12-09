# One-off release: List stock ended-while-in-stock count, order switch panels count only open differences, Cardmarket publication to-do checks the new core

Misleading counts on List stock and the order switch panels; old Cardmarket check would break in phase 6

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 03cc9c5f20a2c1ced4ddb89f1581828fc12e8fb2 (archive SHA-256 cf85ba8a8b07cc6b13e667dae33119a090c67bc0ac605d36395d11ff205a5bdb); commits since the live backend:

- 03cc9c5f fix: Cardmarket publication to-do ignores cards the new core has live
- d776315c fix: order switch panels count only orders that still differ
- 5e571ca2 fix: eBay order comparison takes off remitted VAT only when it is the whole gap
- 41b07f9b fix: List stock separates eBay listings ended while in stock from waiting ones

## Exact-source validation

Home VM validation passed from 2026-12-09T16:55:12Z to 2026-12-09T17:21:18Z (26 min) with check plan proof=true, browser=functional. Phases: install 46s, source 386s, local-stack 488s, backend-scripts 290s, proof-standard-a 276s, proof-standard-b 264s, proof-recovery 303s, proof-inventory 0s. Backend units: 5385 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T165430Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:244ffd2aefbabb28871b58621084241e5cbe8ea6ba0f9c3085cda4948860201c
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:850f4e8e0a9aa56cd3697a52d469b0f7d4045abb44f4fc0f379495bc2300df14 (1fbfab633a475ae7db39c6bc109c2507916f7472), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T17:26:30Z; live verification pending.

## Verified completion

At 2026-12-09T17:29:11Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:244ffd2aefbabb28871b58621084241e5cbe8ea6ba0f9c3085cda4948860201c, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T17:29:49Z three consecutive uncached checks confirmed the exact backend and storefront identities.
