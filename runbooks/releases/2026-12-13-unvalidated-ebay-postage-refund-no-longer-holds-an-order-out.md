# One-off release: Unvalidated: eBay postage refund no longer holds an order out of pick runs

The owner refunded the postage on eBay order 14-15551-58818 (#359) so it can ship with another order. eBay records that refund against the line, so the order was held as card refunded and left out of Pack and pick runs. d24cf543 holds a line only when its refunds add up to its full price. Also carries Cardmarket sign-in To-do wording and 6-hourly sign-in alerts (a32c21cb), quick-add hydration (e9bda994), #256 and Jumpstart To-do wording. Each passed typecheck and its unit tests on the home server; chain55's Validate source lane passed at de133f0e; its read-only browser lane failed and is being fixed separately.

Owner approval: "Owner, 13 Dec: expedite the pick run fix from the other session. Release it without validation, then fix the validation". Exact main source 6d40d0ff0b79361b8fdbbf22a565e284093e4c01 (archive SHA-256 98fdaa416062ae8c042767ee4a66e38071ddf6732dab3d8e357bb94ac3055b2e); commits since the live backend:

- 6d40d0ff docs: old eBay order To-do checks already removed
- a32c21cb fix: Cardmarket sign-in alerts repeat every 6 hours while unfixed
- de133f0e test: quick-add unit test stubs the hydration hook
- 05793c0a fix: List stock page type carries the eBay planner
- 8d0dc5b9 fix: Cardmarket sign-in advice also when the worker stops claiming reads
- d24cf543 fix: eBay postage refund on a line no longer holds the order out of pick runs
- 5c69aa56 fix: To-do says sign in when Cardmarket signed the worker out
- e9bda994 fix: quick-add waits for hydration, so an early tap is not lost
- d6835538 fix: To-do explains the Jumpstart List now stop in plain words, with List again
- b2fa2c1b fix: To-do says how to close a sent Cardmarket order never despatched in Click & Drop

## Exact-source validation

NOT VALIDATED. The owner asked for this release without home VM validation: "expedite the pick run fix from the other session. Release it without validation, then fix the validation". Validation of this source follows separately.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:7b60322db407f83b53e6dd1007b5480364d71a47e64b9a985eb12dac48893562
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:868176f2aa136c0554798195ecd7a806b8c468691ced1601fda8a84aa7e7ec43 (018330a412c1c59672c578959c33a7495a940d84), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-13T18:38:06Z; live verification pending.

## Verified completion

At 2026-12-13T18:40:13Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7b60322db407f83b53e6dd1007b5480364d71a47e64b9a985eb12dac48893562, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-13T18:40:54Z three consecutive uncached checks confirmed the exact backend and storefront identities.

## Follow-up validation

At 19:21 UTC on 13 Dec the home VM validated this exact source (6d40d0ff) against the last validated release 018330a4 (start --validate-from): plan proof=true browser=full; install 50s, source 380s, local-stack 638s, backend-scripts 423s, proof-standard-a 413s, proof-standard-b 410s, proof-recovery 443s; zero failed or retried browser tests. Evidence /srv/freesplash-ci/admin (release folder main-6d40d0ff-release-20261213-3).
