# One-off release: To-do source time limit; shelf bins vs stock item; clearer purchase error

Price review query hung the Actions page; bins mismatch blocked a delivery

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source c97604cea44cd2fe29209ea1043bdae68978be28 (archive SHA-256 628878c26d748b138e49f8709302f2b9c76260d0d92328ceb0c3bb31780992df); commits since the live backend:

- c97604ce To-do: say when the daily For Claude run has stopped reporting
- ad8f124c fix(prices): stop the price review query running for minutes
- 4cbcdfed To-do shelf bins item: name orders fulfilled without being picked
- 55ee9f19 To-do: name products whose shelf bins don't add up to stock
- 994d1075 To-do: a source that takes over 20 s shows as unavailable
- e941dbcf Purchases: say which product's bins and stock differ, and by how much

## Exact-source validation

Home VM validation passed from 2026-12-19T12:24:26Z to 2026-12-19T12:38:26Z (14 min) with check plan proof=true, browser=functional. Phases: install 50s, source 263s, proof-standard-a 441s, backend-scripts 458s, proof-standard-b 468s, proof-recovery 507s, local-stack 525s, proof-inventory 0s. Backend units: 5762 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T122342Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:02c27f9ecfe87adc496148c5dfd10824036ca1472368c09cf19dd5aa8020e4fc
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:f2b3b311fe09846fdb61f7b89956db39f72307a0cf3a59ad9b5a57c6c516d49e (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ff3de502edd2100cf4c03f3e8d258fb966038b060cf18c46a2af19cc9cbdef07 (0580da28b4afd728e4db43931d4aab574449b702), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:f2b3b311fe09846fdb61f7b89956db39f72307a0cf3a59ad9b5a57c6c516d49e (9ae702fadd884d367af5221261d9e2c81ccb8ab8). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T12:40:17Z; live verification pending.

## Verified completion

At 2026-12-19T12:43:06Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:02c27f9ecfe87adc496148c5dfd10824036ca1472368c09cf19dd5aa8020e4fc, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:f2b3b311fe09846fdb61f7b89956db39f72307a0cf3a59ad9b5a57c6c516d49e; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T12:43:36Z three consecutive uncached checks confirmed the exact backend and storefront identities.
