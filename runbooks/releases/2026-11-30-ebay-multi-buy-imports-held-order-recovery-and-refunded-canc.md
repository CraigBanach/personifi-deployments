# One-off release: eBay multi-buy imports, held-order recovery and refunded cancellations

eBay multi-buy promotions stopped every multi-quantity eBay order from becoming a Medusa order (5 recovered manually as #272-276). This release reads eBay promotions as exact line discounts, never lets a financial mismatch stop an order (it imports from eBay line totals and flags metadata.marketplace_financial_review), lets reserved-order recovery accept eBay's later revision, recovers financially held orders hourly, and reflects eBay cancellations that arrive fully refunded (e.g. #277). Also ships the attached-order page pick fix (7cf6a05d, 847a7f44).

Owner approval: "Yes, release it (29 Nov); Yes, I accept (30 Nov, accepting the checkout-states basket-count retry)". Exact main source b3a77eb245b0d5b407309aae1757d147723a9ae4 (archive SHA-256 5fc07e343e4ae0c036fd93530c9e6b32872a6403980aa20484eade278e6304e7); commits since the live backend:

- b3a77eb2 fix: reflect eBay cancellations that arrive fully refunded
- 5268f798 fix: never let eBay financial formats stop a Medusa order
- 847a7f44 test: cover attached-order routing in the order-page pick route
- 7cf6a05d fix: pick attached marketplace orders from the order page

## Exact-source validation

Home VM validation passed from 2026-11-30T17:34:48Z to 2026-11-30T17:48:22Z (14 min) with check plan proof=true, browser=functional. Phases: install 47s, source 486s, proof-standard-a 525s, proof-standard-b 527s, proof-recovery 552s, local-stack 652s, backend-scripts 281s, proof-inventory 0s. Backend units: 4994 passed, 0 failed. Browser results: stateful 37, readonly 46, zero unexpected and zero flaky. Multichannel proof: 636 passed exactly once (269 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261130T173408Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c19ec2af9a0dc82f37ad2010fa2825b2d338efd8a3ea12820d4f6a643d578666
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:587b722ae8f7207fec08076a046e84864539efd2118d672b18ce66f45cf7a81b (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:a07085ce87512ae23efdc53a0309618b7a5e0a8ab23f5ed8c7a2ef9b87caf150 (fc0caec7d8c7d73db9fa6dc55789a574bba42fec), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:587b722ae8f7207fec08076a046e84864539efd2118d672b18ce66f45cf7a81b (bc8a04513f59c719adc1bc199a42c1a95ffba6ad). No migrations.

## Managed rollout

Worker drain acknowledged zero active jobs before submission. Every non-release manifest field is preserved; config/catalog execution stay false. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-11-30T18:09:13Z; live verification pending.

## Verified completion

At 2026-11-30T18:13:16Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-11-30T18:13:33Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: 68d420fe3ce993b44f4163df17a08bc9f12becbe.
