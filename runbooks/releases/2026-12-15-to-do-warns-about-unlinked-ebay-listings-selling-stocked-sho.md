# One-off release: To-do warns about unlinked eBay listings selling stocked shop products

One review To-do item per eBay connection lists live, unlinked old listings whose title is a stocked shop product (19 on prod), so they get linked before a sale leaves shop stock too high.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 97937ea70140e205a81b1255712480bdb76d2516 (archive SHA-256 92e42a214b79afefedce6a5bea3224393a4e6d7ff67445079890ab3cb8206e1e); commits since the live backend:

- 97937ea7 feat: To-do warns about unlinked eBay listings selling stocked shop products
- 81096743 docs: phase 6 inventory: planner/shadows heads and To-do source counts per branch

## Exact-source validation

Home VM validation passed from 2026-12-15T15:01:56Z to 2026-12-15T15:14:07Z (12 min) with check plan proof=true, browser=functional. Phases: install 51s, source 225s, proof-standard-a 391s, proof-standard-b 402s, backend-scripts 413s, proof-recovery 442s, local-stack 454s, proof-inventory 0s. Backend units: 5408 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T150116Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:6be57a46ca6945703a0aa3feaa6d29f87d530dca6e60f6ff7c51b917c37fa071
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b3ff72248a13753092d4b88582f61d3df753211267daee4cf46afca89d6bce61 (c4ec09c9e59cef25b144921de0ca2daadbd19778), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T15:16:18Z; live verification pending.

## Verified completion

At 2026-12-15T15:18:32Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6be57a46ca6945703a0aa3feaa6d29f87d530dca6e60f6ff7c51b917c37fa071, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T15:19:08Z three consecutive uncached checks confirmed the exact backend and storefront identities.
