# One-off release: The search box suggests products while typing

After three letters the search box offers up to six in-stock products with picture, set, price and stock. It works by keyboard and on phones, limits how many lookups run at once, and falls back to the plain search form.

Owner approval: "Owner, 29-30 Dec 2026: asked 'Can finished work go live overnight without asking you?' (anything finished that passes validation, including changes customers will see), answered 'Yes'; and 'get a session to work on this' for the search and list finder brief". Exact main source 313edbb6be4853d571829ffffec530f40d643314 (archive SHA-256 9b9d813f06d77040ee2d66f669201fafa6af8026be78d0d79c6d564caedbaf10); commits since the live backend:

- 313edbb6 feat(shop): suggest products while typing in the search box

## Exact-source validation

Home VM validation passed from 2026-12-30T01:05:21Z to 2026-12-30T01:20:05Z (15 min) with check plan proof=true, browser=full. Phases: install 53s, source 252s, proof-standard-a 405s, proof-recovery 431s, backend-scripts 436s, proof-standard-b 443s, local-stack 578s, proof-inventory 0s. Backend units: 5831 passed, 0 failed. Browser results: stateful 39, readonly 108, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261230T010439Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:3c70e4e12e5a8cb345fa22a12f605fc4626e2b2e64ce652980fa8a6a2b3a9a47
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:7306f8dc8811076f35ecc3dc12bc01925cfdcebbd3d164090dc176a9d54a5bcd

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ef88f7264efa578193b684731d7a925f67f09bf0835da2401e2401a25ed1b5fc (e09177949197f2265b1a011444407edd85924464), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:e5c8395b2a7f1a57a0500923cfbf3419ca5828d972230d8c95a4892c84c92690 (e09177949197f2265b1a011444407edd85924464). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-30T01:23:23Z; live verification pending.

## Verified completion

At 2026-12-30T01:25:48Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3c70e4e12e5a8cb345fa22a12f605fc4626e2b2e64ce652980fa8a6a2b3a9a47, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:7306f8dc8811076f35ecc3dc12bc01925cfdcebbd3d164090dc176a9d54a5bcd; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-30T01:26:11Z three consecutive uncached checks confirmed the exact backend and storefront identities.
