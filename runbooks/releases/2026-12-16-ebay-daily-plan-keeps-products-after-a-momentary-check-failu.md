# One-off release: eBay daily plan keeps products after a momentary check failure

A check that failed for a moment dropped the product from the daily eBay plan until a later sweep (232 products on 16 Dec). It now stays in the plan and shows as waiting.

Owner approval: "Yes to the rest (owner, 16 Dec 2026, to fixing and releasing the temporary-failure bug)". Exact main source b6719dc0ef9638cc04a9e2df6f347a149043b91d (archive SHA-256 6973f8dce909be055017d7825c0708512264b7520f75d3de3e1124748004aa0b); commits since the live backend:

- b6719dc0 fix: a momentary eBay check failure no longer drops a product from the daily plan
- 154b57c0 test: SortSwift copy fixtures use the stored card-number form
- dea793c8 feat(sortswift): list each card on its own with its scans as the photos

## Exact-source validation

Home VM validation passed from 2026-12-16T11:30:33Z to 2026-12-16T11:45:13Z (15 min) with check plan proof=true, browser=full. Phases: install 96s, source 225s, backend-scripts 409s, proof-standard-a 410s, proof-standard-b 427s, proof-recovery 456s, local-stack 558s, proof-inventory 0s. Backend units: 5458 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261216T112953Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:9d6b5e8162056c00f95e020acf541b43afe0e653f3479a192621c6ce83566b62
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9a72518a1f4516e4f05b3dea00b0f71b78c960a33a5f09f054032ec3ce779abc (e15a96035c8e116c8112ab1838d6877406be196a), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T11:47:34Z; live verification pending.

## Verified completion

At 2026-12-16T11:49:07Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9d6b5e8162056c00f95e020acf541b43afe0e653f3479a192621c6ce83566b62, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T11:49:24Z three consecutive uncached checks confirmed the exact backend and storefront identities.
