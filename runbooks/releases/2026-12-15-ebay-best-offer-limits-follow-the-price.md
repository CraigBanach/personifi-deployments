# One-off release: eBay Best Offer limits follow the price

Best Offer limits stayed put when prices rose, so eBay auto-accepted too low on 63 live listings (order 364: 151.00 on a 166.79 listing). The stock engine now moves limits with the price, and the percentages are set on Channels, eBay, Best Offer.

Owner approval: "Yes, also make this editable in the Medusa UI (owner, 15 Dec, to: build this fix and release it to production)". Exact main source a2b4dda442902fab52ac8e0117da5829a82b07a0 (archive SHA-256 e14a099ca927b1d8999762573ff3bd56c02e23d22c649b9dfd79f3ab94fe203a); commits since the live backend:

- a2b4dda4 fix: eBay Best Offer limits follow the price up and down; set on Channels → eBay → Best Offer

## Exact-source validation

Home VM validation passed from 2026-12-15T19:51:52Z to 2026-12-15T20:04:18Z (12 min) with check plan proof=true, browser=functional. Phases: install 56s, source 229s, proof-standard-a 391s, proof-standard-b 413s, backend-scripts 414s, proof-recovery 447s, local-stack 461s, proof-inventory 0s. Backend units: 5419 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T195111Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c46d73b49c55e7cdb5920ccef209754fa26e5ebc01a7a7a3546ef47ffde3cbd7
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:01ae0e8e14041adae69700839d418a0dfeb5d8f2ecfff87292ec98d5c4e127f1 (700d41b569e9e2336a11d073793bfa6521e11d83), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261215200000EbayBestOffer.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T20:06:17Z; live verification pending.

## Verified completion

At 2026-12-15T20:09:05Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c46d73b49c55e7cdb5920ccef209754fa26e5ebc01a7a7a3546ef47ffde3cbd7, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T20:09:36Z three consecutive uncached checks confirmed the exact backend and storefront identities.
