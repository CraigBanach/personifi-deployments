# One-off release: Paste a card list to see what is in stock and add it together

A new page reads a pasted deck or want list, shows which cards are in stock with a choice of printing, condition and quantity, and adds the chosen ones in one basket update. Stock and price are checked again when adding. Pasted text is never logged or recorded.

Owner approval: "Owner, 29-30 Dec 2026: asked 'Can finished work go live overnight without asking you?' (anything finished that passes validation, including changes customers will see), answered 'Yes'; and 'get a session to work on this' for the search and list finder brief". Exact main source e7fa63db487ff6c2db95b679a0d5acfb0586163c (archive SHA-256 67f32eaac7ad06cd4e8479ca4c656b3fd89ed711f615fe9b165ee2b73f51976b); commits since the live backend:

- e7fa63db feat(shop): paste a card list to see what is in stock and add it together

## Exact-source validation

Home VM validation passed from 2026-12-30T01:53:10Z to 2026-12-30T02:07:56Z (15 min) with check plan proof=true, browser=full. Phases: install 56s, source 253s, proof-standard-a 401s, proof-recovery 424s, backend-scripts 427s, proof-standard-b 438s, local-stack 577s, proof-inventory 0s. Backend units: 5847 passed, 0 failed. Browser results: stateful 41, readonly 108, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261230T015228Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:9b514d7d943cc3900bb2ae688b783d995f6494a54bd7c97fe7a0a6bdad348671
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:23904a6760914bc59b92811baa132d01f744237fcf3561f64cbe25b99d64c65d

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3c70e4e12e5a8cb345fa22a12f605fc4626e2b2e64ce652980fa8a6a2b3a9a47 (313edbb6be4853d571829ffffec530f40d643314), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:7306f8dc8811076f35ecc3dc12bc01925cfdcebbd3d164090dc176a9d54a5bcd (313edbb6be4853d571829ffffec530f40d643314). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-30T02:11:40Z; live verification pending.

## Verified completion

At 2026-12-30T02:14:16Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9b514d7d943cc3900bb2ae688b783d995f6494a54bd7c97fe7a0a6bdad348671, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:23904a6760914bc59b92811baa132d01f744237fcf3561f64cbe25b99d64c65d; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-30T02:14:59Z three consecutive uncached checks confirmed the exact backend and storefront identities.
