# One-off release: Relist an eBay listing that was ended on eBay

Listings ended in Seller Hub (or by eBay) stayed blocked as ended_or_unknown_offer_requires_reviewed_transition with no way back. Adds a Relist on eBay button on the eBay sales-channel status list: preview reads eBay fresh, confirm records the verified end and queues a List now request; the next sync deletes the ended offer and creates a fresh listing at current pricing, advancing stock coverage. Needed now for the Bloomburrow Play Booster listing ended for a wrong price.

Owner approval: "Yes, continue with everything (owner, 30 Nov 2026, after: Shall I promote it?)". Exact main source f0ab950c8554c9d452c15375becbe822c744607e (archive SHA-256 cb17b03230476dfee99015595c4d4240710f04c565b444f4a54b5d2c46d00dfb); commits since the live backend:

- f0ab950c feat: relist an eBay listing that was ended on eBay

## Exact-source validation

Home VM validation passed from 2026-11-30T18:32:06Z to 2026-11-30T18:45:46Z (14 min) with check plan proof=true, browser=functional. Phases: install 48s, source 494s, proof-standard-a 540s, proof-standard-b 544s, proof-recovery 574s, local-stack 627s, backend-scripts 276s, proof-inventory 0s. Backend units: 5008 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261130T183127Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c23392e9bddb9c6c180948de42d1bd8132c7f2c42532d3d807fa08012f2060d5
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:587b722ae8f7207fec08076a046e84864539efd2118d672b18ce66f45cf7a81b (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c19ec2af9a0dc82f37ad2010fa2825b2d338efd8a3ea12820d4f6a643d578666 (b3a77eb245b0d5b407309aae1757d147723a9ae4), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:587b722ae8f7207fec08076a046e84864539efd2118d672b18ce66f45cf7a81b (bc8a04513f59c719adc1bc199a42c1a95ffba6ad). No migrations.

## Managed rollout

Worker drain acknowledged zero active jobs before submission. Every non-release manifest field is preserved; config/catalog execution stay false. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-11-30T18:52:53Z; live verification pending.

## Verified completion

At 2026-11-30T18:56:59Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-11-30T18:57:11Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: 2c541deb0f72857b8853326c0c067a9113029349.
