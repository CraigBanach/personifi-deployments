# One-off release: eBay deals and combined postage are Medusa discounts

Owner: keep eBay offers and combined postage as discounts, not lower prices. Lines keep the listed price with a line discount (eBay promotion text); postage keeps eBay postage with a combined-postage discount. Total and recorded payment are what the buyer paid.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source f195f9fb27a531878cc4d646e14f8af830a335dd (archive SHA-256 792550aad04bb86acce676a94a16365de478fe59010d77731b8bb4a30240a3a3); commits since the live backend:

- f195f9fb fix: eBay deals and combined postage are Medusa discounts on the order

## Exact-source validation

Home VM validation passed from 2026-12-15T20:55:15Z to 2026-12-15T21:07:32Z (12 min) with check plan proof=true, browser=functional. Phases: install 52s, source 225s, proof-standard-a 388s, proof-standard-b 412s, backend-scripts 414s, proof-recovery 444s, local-stack 460s, proof-inventory 0s. Backend units: 5421 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T205432Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:579ac1648fa39c45ecac37ba49f81becb45450e1749a154545da58017c58ed60
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c46d73b49c55e7cdb5920ccef209754fa26e5ebc01a7a7a3546ef47ffde3cbd7 (a2b4dda442902fab52ac8e0117da5829a82b07a0), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T21:09:35Z; live verification pending.

## Verified completion

At 2026-12-15T21:12:26Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:579ac1648fa39c45ecac37ba49f81becb45450e1749a154545da58017c58ed60, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T21:12:54Z three consecutive uncached checks confirmed the exact backend and storefront identities.
