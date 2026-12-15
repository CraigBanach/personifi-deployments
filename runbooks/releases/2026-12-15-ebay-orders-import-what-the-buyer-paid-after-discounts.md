# One-off release: eBay orders import what the buyer paid after discounts

New-core eBay import ignored coupons (discountedLineItemCost) and the combined-postage discount (deliveryDiscount): 5 of 16 orders overstated by 36.22 GBP. Lines and postage now use what the buyer paid.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 700d41b569e9e2336a11d073793bfa6521e11d83 (archive SHA-256 40e49129d188b63e9b34ee5bcc01ba54faa3a3d4b5f3d7dd190c6a0c64698128); commits since the live backend:

- 700d41b5 fix: eBay orders import what the buyer paid, after coupons and combined postage

## Exact-source validation

Home VM validation passed from 2026-12-15T19:23:15Z to 2026-12-15T19:35:40Z (12 min) with check plan proof=true, browser=functional. Phases: install 50s, source 228s, proof-standard-a 393s, proof-standard-b 410s, backend-scripts 413s, proof-recovery 445s, local-stack 466s, proof-inventory 0s. Backend units: 5414 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T192232Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:01ae0e8e14041adae69700839d418a0dfeb5d8f2ecfff87292ec98d5c4e127f1
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ae2439bff928ce3a1ab7059e36ed5531af4202712d17f50af219c58d7eefcac8 (bf819d5b9b2c06af7465304056526ad68935b75e), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T19:37:40Z; live verification pending.

## Verified completion

At 2026-12-15T19:39:41Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:01ae0e8e14041adae69700839d418a0dfeb5d8f2ecfff87292ec98d5c4e127f1, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T19:39:58Z three consecutive uncached checks confirmed the exact backend and storefront identities.
