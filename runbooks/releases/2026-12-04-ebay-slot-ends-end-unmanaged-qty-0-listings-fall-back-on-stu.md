# One-off release: eBay slot ends: end unmanaged qty-0 listings, fall back on stuck ends, skip refused candidates; eBay per-order fees

Slot ends now end quantity-zero listings Medusa has no record of at renewal (live quantity checked first); ends stuck behind a review block are ended by item number instead of renewing; the plan skips candidates the publisher refused until edited; content/policy blocks log the missing detail. Carries 0d600646 (eBay per-order selling fees, with a migration and a read-only backfill).

Owner approval: "But get the release out anyway". Exact main source 6741abfffed16aff9d66cfdbc24257d6b0b1fd47 (archive SHA-256 4783979021f218043311d200ad0c6348391d15795113a04a7470927767418040); commits since the live backend:

- 6741abff fix: slot plan skips refused candidates; stuck slot ends fall back to ending by item
- 3d124c49 feat: slot ends end quantity-zero eBay listings Medusa doesn't manage
- 0d600646 feat: record eBay per-order selling fees for profit and bookkeeping

## Exact-source validation

Home VM validation passed from 2026-12-04T10:17:35Z to 2026-12-04T10:42:27Z (25 min) with check plan proof=true, browser=full. Phases: install 53s, source 341s, local-stack 512s, backend-scripts 282s, proof-standard-a 265s, proof-standard-b 253s, proof-recovery 292s, proof-inventory 0s. Backend units: 5149 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261204T101653Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c91b29e1725761a1712f3ad0a33452b021ecbe2e7902afc66ebccbf554e57fae
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:61b2f6e2b8869400395a3929e82c3a46d0d654b1ed492e93966fe5f736f0d341 (cbdd5ae019e2653522a5ff0985df9b21d490e764), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (e584628a58a2f5c82428eeb0feae27507c5fe0b2). This release includes migrations (apps/backend/src/migration-scripts/backfill-ebay-marketplace-fees.ts, apps/backend/src/modules/purchasing/migrations/Migration20261203210000.ts): automatic rollback is disabled.

## Managed rollout

Deployed on the Hostinger box through Coolify (tcg-store infra/coolify/deploy-release.sh): Medusa worker stopped, migrations run once from the new image, then rolling updates of web and storefront (the old container serves until the new one is healthy) and a worker redeploy. Worker drain acknowledged zero active jobs before submission. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-04T10:43:14Z; live verification pending.

## Verified completion

At 2026-12-04T10:45:08Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-12-04T10:45:09Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: 46ac4259f55ff1b2b6f68e9e94d2aa8c451e6e75.
