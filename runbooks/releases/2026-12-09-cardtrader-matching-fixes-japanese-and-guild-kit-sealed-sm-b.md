# One-off release: CardTrader matching fixes (Japanese and guild-kit sealed, SM base set and promos, unnumbered tokens), sealed to-do, eBay order comparison VAT allowance

Sealed and singles skipped by CardTrader auto-mapping; eBay order comparison counted eBay-remitted VAT as a difference

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 1fbfab633a475ae7db39c6bc109c2507916f7472 (archive SHA-256 b13483833bc8e5e394a13225797530fc04c84bb20603a749f9d254792787460b); commits since the live backend:

- 1fbfab63 fix: eBay order comparison allows for VAT eBay collects and remits
- 01ba54d4 feat: eBay order comparison says what eBay charged
- f0d1fc1b fix: valuable-sealed to-do skips products CardNexus's catalogue lacks
- b8b90ee9 fix: CardTrader mapping finds tokens CardTrader leaves unnumbered
- b7d7cbea feat: one-off ship for a sent Cardmarket order with no recorded despatch
- b30ce57b fix: CardTrader mapping finds an era's own base set and promos
- e3a0ad24 feat: push changed product photos to eBay straight away
- e9e515e5 fix: CardTrader sealed matching finds a set CardTrader names in the plural
- a07a58d8 fix: CardTrader sealed matching ignores the language in our title

## Exact-source validation

Home VM validation passed from 2026-12-09T16:17:30Z to 2026-12-09T16:44:29Z (27 min) with check plan proof=true, browser=full. Phases: install 51s, source 411s, local-stack 600s, backend-scripts 311s, proof-standard-a 277s, proof-standard-b 262s, proof-recovery 306s, proof-inventory 0s. Backend units: 5384 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261209T161650Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:850f4e8e0a9aa56cd3697a52d469b0f7d4045abb44f4fc0f379495bc2300df14
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:d177510137397a28a8f879cef46853aa09bc0c13967d022a9ce2a048315e9120 (3718decc4dca02ff9515a863867b1a92b381a49b), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261209150000ProductPhotoChanges.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T16:49:55Z; live verification pending.

## Verified completion

At 2026-12-09T16:53:04Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:850f4e8e0a9aa56cd3697a52d469b0f7d4045abb44f4fc0f379495bc2300df14, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T16:53:44Z three consecutive uncached checks confirmed the exact backend and storefront identities.
