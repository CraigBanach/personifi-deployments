# One-off release: CardBid sealed products

Owner chose singles and sealed for CardBid: sealed products now match CardBid products of the same set and name (booster box = display) and list as new. Channel stays off.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 927a094aef79c289bad87a65fb84fee3ad38bd2b (archive SHA-256 b87b6fd15a240ed3d0ed392268741634d130eefb267c979e001f54a7cc264c53); commits since the live backend:

- 927a094a feat(cardbid): sealed products, matched by set and product name

## Exact-source validation

Home VM validation passed from 2026-12-22T17:16:15Z to 2026-12-22T17:28:51Z (13 min) with check plan proof=true, browser=functional. Phases: install 51s, source 238s, proof-standard-a 378s, proof-recovery 404s, backend-scripts 415s, proof-standard-b 418s, local-stack 467s, proof-inventory 0s. Backend units: 5661 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261222T171533Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:afd9a44db5b6bbcf133434ce9417db3d6c75ff34081ff267b9120aa3e524077b
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ea9d24f5d4770eeeda2b37de676c19938b18e1c6a1cc3f05ebb515b370528560 (fc655f255e1565a98f63f5abd70f6875a6a278d7), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-22T17:31:06Z; live verification pending.

## Verified completion

At 2026-12-22T17:32:50Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:afd9a44db5b6bbcf133434ce9417db3d6c75ff34081ff267b9120aa3e524077b, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-22T17:33:24Z three consecutive uncached checks confirmed the exact backend and storefront identities.
