# One-off release: Basket shows card name and printing details; no false eBay listing alert after a release

Basket lines ran a single's whole title together; they now match the order pages and show the condition. A release restarting the worker overnight sent a false 'eBay listed nothing new' email and left interrupted listings unseen; those now reach To-do.

Owner approval: "Owner's standing instruction, 13 Dec 2026: 'Never wait for my go' (finished, validated work on main is released without asking)". Exact main source 3e0e04ead0fac4f842fe7362e30cc24f7de5d26d (archive SHA-256 476ef9c1a70428a37596f383f945dd126ad109c735fe705eaf1f8a81fbf3890a); commits since the live backend:

- 3e0e04ea feat(storefront): basket shows card name and printing details; condition from the stock code
- 479b3e62 fix(ebay): no missing-batch email while a release delays it; interrupted creates and ends reach To-do
- d5d9b7b5 feat(shop): show a single's condition in search suggestions

## Exact-source validation

Home VM validation passed from 2026-12-30T11:13:37Z to 2026-12-30T11:28:29Z (15 min) with check plan proof=true, browser=full. Phases: install 52s, source 252s, proof-standard-a 408s, backend-scripts 428s, proof-recovery 431s, proof-standard-b 448s, local-stack 585s, proof-inventory 1s. Backend units: 5848 passed, 0 failed. Browser results: stateful 41, readonly 112, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261230T111254Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:2785ae5c52e4b6b4e512a6926a753e3c4f371002bb72b45a72bace2faf0c285a
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:ea6d4816ccfd2f9896139a361a3646f972d1a0f27f500638ff7a55a037342e54

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9b514d7d943cc3900bb2ae688b783d995f6494a54bd7c97fe7a0a6bdad348671 (e7fa63db487ff6c2db95b679a0d5acfb0586163c), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:f99a826c07096e87e6a722bf9116ce8a15ba17096a5de572f3f14e6728684ae7 (d5d9b7b52500e2437c3ed960721915a409a46196). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-30T12:39:59Z; live verification pending.

## Verified completion

At 2026-12-30T12:42:39Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:2785ae5c52e4b6b4e512a6926a753e3c4f371002bb72b45a72bace2faf0c285a, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:ea6d4816ccfd2f9896139a361a3646f972d1a0f27f500638ff7a55a037342e54; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-30T12:43:18Z three consecutive uncached checks confirmed the exact backend and storefront identities.
