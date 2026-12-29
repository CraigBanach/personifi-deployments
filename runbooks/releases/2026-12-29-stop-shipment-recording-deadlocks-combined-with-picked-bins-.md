# One-off release: Stop shipment recording deadlocks; combined with picked bins and multi-card set listing

The unused shared-packaging database guard took locks in opposite orders, so Postgres stopped eBay shipments #433, #418 and #429 on 28 Dec and one urgent email was sent. The guard now takes no locks while no shared packaging exists, and a deadlocked fulfilment is retried at once. Also includes the CardTrader nothing-sent order fix (#415), the shipped-back alert fix (#382), eBay multi-card set listings, picked bins on the stock screens and the Click & Drop order name on the order page. Owner chose one combined release in place of a separate e05e9ef9 release.

Owner approval: "combined. Get it live". Exact main source 893fc0285feba4e4509266782ddea3f2feaca59c (archive SHA-256 4bae29b45af73efdcaccaec9d4aae9cf04465e9a89b34f2144b6e46e4370f1d7); commits since the live backend:

- 893fc028 fix(shared-stock): the unused bundle guard takes no locks, so shipments stop deadlocking
- e05e9ef9 fix(admin): one picked-bin row per bin and order; cover it in the multichannel proof
- 44a01706 fix(orders): retry a deadlocked fulfilment at once; a CardTrader order with nothing sent is cancelled
- 7ce6b6e0 fix(ebay): list a multi-card set as a set, not a single card
- f7976dbf feat(admin): show which bins picked, unshipped cards came from
- 19a75d8e feat(admin): name the Click & Drop order to open and copy its reference

## Exact-source validation

Home VM validation passed from 2026-12-29T09:51:28Z to 2026-12-29T10:04:38Z (13 min) with check plan proof=true, browser=functional. Phases: install 53s, source 252s, proof-standard-a 394s, proof-recovery 412s, proof-standard-b 425s, backend-scripts 432s, local-stack 484s, proof-inventory 0s. Backend units: 5760 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261229T095045Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:cf0098c1cfffcefdf5a50270895d712f8cf2ec18687c75f622ad745010d7aa14
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:4efb7b8975231fef3b094f404a8c53640e540a207c0db9ac3ecdbb9aa938c883 (bd5125df72242f4d81ffd4c7a3acd73d4e918874), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (cc3ec72a0b652fd12c979038f6caa2df9e0a8c6e). This release includes migrations (apps/backend/src/modules/shared-stock/migrations/Migration20261228171937SharedPackagingGuardIdle.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-29T10:07:20Z; live verification pending.

## Verified completion

At 2026-12-29T10:10:19Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:cf0098c1cfffcefdf5a50270895d712f8cf2ec18687c75f622ad745010d7aa14, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-29T10:10:39Z three consecutive uncached checks confirmed the exact backend and storefront identities.
