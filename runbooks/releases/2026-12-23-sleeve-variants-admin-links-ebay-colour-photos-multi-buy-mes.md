# One-off release: Sleeve variants, admin links, eBay colour photos, multi-buy message

Ships main up to cc3ec72a: per-variant bins and instant variant photo switch (aea91fa5), admin cross-links (e1a97b66), eBay colour-listing photo refresh with nullable migration (ead4d7b2), live multi-buy saving on product pages (cc3ec72a). Owner asked to release everything.

Owner approval: "I told you to release stuff, didn't i? ... Get everything released (owner, 23 Dec morning)". Exact main source cc3ec72a0b652fd12c979038f6caa2df9e0a8c6e (archive SHA-256 c02b4289b313b7a3676ac4c01e38b0d32e02ffb97ad970a384e3a9b4cd884107); commits since the live backend:

- cc3ec72a fix(multi-buy): read the option name through the Product module
- 02670deb test(multi-buy): give the real-Medusa proof time to migrate a fresh database
- c4d6640a feat(storefront): live multi-buy saving on the product page
- ead4d7b2 test(ebay): variation photo refresh SQL and migrations against PostgreSQL
- b4df87af feat(ebay): refresh photos on live listings with colour choices
- e1a97b66 admin: link products, variants, orders and customers across the admin; ranking explainer on Listing slots
- aea91fa5 storefront: picking a variant switches its photos at once, without a server render
- 4b0de96f admin: bins on the variant page, one line per variant and one bin for every variant on the product page

## Exact-source validation

Home VM validation passed from 2026-12-23T08:49:24Z to 2026-12-23T09:04:34Z (15 min) with check plan proof=true, browser=full. Phases: install 68s, source 253s, proof-standard-a 421s, backend-scripts 437s, proof-recovery 443s, proof-standard-b 460s, local-stack 587s, proof-inventory 0s. Backend units: 5721 passed, 0 failed. Browser results: stateful 39, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261223T084840Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:19ff728d31b915289eb36b3384c14e31a538a414c90ae3fbf7cfa5b36b853896
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:a59d445e78a27f732476b7345c419fd1f864be3bf65d821703def0e75ec3ddd5 (77127b9e80b7ed61d681528876ff1725b0a3498e), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261223150000EbayVariationPhotoSync.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-23T09:07:49Z; live verification pending.

## Verified completion

At 2026-12-23T09:10:49Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:19ff728d31b915289eb36b3384c14e31a538a414c90ae3fbf7cfa5b36b853896, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-23T09:11:09Z three consecutive uncached checks confirmed the exact backend and storefront identities.
