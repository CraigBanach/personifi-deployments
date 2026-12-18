# One-off release: eBay hold-one-listing, Cardmarket auto-search + To-do, price look-ups, free gift (+test stub)

Hourly eBay sync resilience; Cardmarket 101 item; peer f5fea834 and free gift with 6543b5b4 fix

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 9ae702fadd884d367af5221261d9e2c81ccb8ab8 (archive SHA-256 5d6c3e14493aa203472467fa72ec3a8fdd0a3e5ada463515b444b1f49f238600); commits since the live backend:

- 9ae702fa To-do: Cardmarket item lists only products a person must pick
- 6543b5b4 test: stub the free gift check where storefront tests load cart actions
- a2767997 Cardmarket: search singles with no Cardmarket id automatically
- fd8b58cc To-do: drop the 'listed but never sold' marketplace item
- cb1f9416 eBay: one unprovable listing no longer stops the hourly sync
- f5fea834 feat(prices): home worker looks up eBay and Cardmarket prices daily
- c79597e8 docs: free gift over a spend threshold
- da1d11bb test: free gift proof does not depend on option order
- dd606606 test: free gift proof takes its database name from the environment
- 7a05f3d7 feat: free gift progress and colour picker in the basket
- 0bd83f54 feat: free gift for website baskets over a spend threshold (backend)
- fb0fbf97 fix: Click & Drop keeps the error when marking an order shipped fails
- 20c9e3d3 test: every eBay operation cancel writes its reconciliation audit

## Exact-source validation

Home VM validation passed from 2026-12-18T16:19:00Z to 2026-12-18T16:34:54Z (16 min) with check plan proof=true, browser=full. Phases: install 52s, source 260s, backend-scripts 478s, proof-standard-a 479s, proof-standard-b 515s, proof-recovery 541s, local-stack 642s, proof-inventory 0s. Backend units: 5721 passed, 0 failed. Browser results: stateful 39, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261218T161820Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:95abfa69c607779595a25911ae23323e65902331c4e00ec8ae7fe78f58fcd19e
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:f2b3b311fe09846fdb61f7b89956db39f72307a0cf3a59ad9b5a57c6c516d49e

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f79247f93f55b54c8da826a834e6c294e850d3c63270615a268f39d765c73dd2 (95e3db934254c99396339333e15be7c95ff8e05d), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (4bd323fa9b34398b2e4735343d8bfeb8a68e4560). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261218180000CardmarketPriceLookupJobs.ts, apps/backend/src/modules/purchasing/migrations/Migration20261218180100.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-18T16:37:58Z; live verification pending.

## Verified completion

At 2026-12-18T16:41:58Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:95abfa69c607779595a25911ae23323e65902331c4e00ec8ae7fe78f58fcd19e, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:f2b3b311fe09846fdb61f7b89956db39f72307a0cf3a59ad9b5a57c6c516d49e, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-18T16:42:19Z three consecutive uncached checks confirmed the exact backend and storefront identities.
