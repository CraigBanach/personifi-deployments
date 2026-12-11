# One-off release: Pick runs split a line across bins; Cardmarket same-day part sales link to their listing

Cardmarket #342: Swamp x2 had no single bin with enough stock, and Island came in with no product because it was listed after the morning census

Owner approval: "Also, get the Swamp fix out". Exact main source a897a899a35eaa7046240cb46eea1146ec2eb86e (archive SHA-256 caacc40191f066b013b2c47b0d2a57ed26693de973dfdc9fb7ed41d8dfc1f497); commits since the live backend:

- a897a899 fix: Cardmarket same-day part sales link to their listing, and late links reach the order
- 89e93d27 feat: To-do flags eBay sales of shop stock through unlinked listings
- 32e4d883 fix: pick a website or new-core marketplace line from several bins
- 0a01a814 test: Cardmarket worker SQL schema has marketplace_listing
- 3ea515c1 feat: Settle cancels an eBay creation that never reached eBay
- 23af608a fix: Settle's reconciliation also accepts a changed shop
- 2b2a09aa fix: new-core eBay orders catch up after an outage longer than two hours
- 6122c744 feat: order panel offers to use a despatched Click & Drop copy
- 22d79552 fix: Settle stuck eBay creations even when the shop has changed since
- 49d7e27d fix: SortSwift intake finds cards listed under a renamed set code
- 53a8be57 fix: retry a Cardmarket submission whose product is only another card's

## Exact-source validation

Home VM validation passed from 2026-12-11T10:48:59Z to 2026-12-11T11:13:54Z (25 min) with check plan proof=true, browser=full. Phases: install 49s, source 365s, local-stack 516s, backend-scripts 280s, proof-standard-a 257s, proof-standard-b 247s, proof-recovery 291s, proof-inventory 0s. Backend units: 5362 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261211T104818Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:bf147d91f2ab4dfd25fe90fc64a15f5f4b53b865cfbc743bafa9d26d672d391a
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f8bfabe1c4f841be56f0f1838c4d130f1e97eda00e374a86949491d16052350f (45c992ca9265f5cf108d7312b6536d8126925793), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-11T11:19:16Z; live verification pending.

## Verified completion

At 2026-12-11T11:22:04Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:bf147d91f2ab4dfd25fe90fc64a15f5f4b53b865cfbc743bafa9d26d672d391a, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-11T11:22:42Z three consecutive uncached checks confirmed the exact backend and storefront identities.
