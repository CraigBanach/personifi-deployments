# One-off release: ops-health counts late line matches

ops-health reports order_lines_matched_24h per marketplace, to confirm eBay late attaches after the owner links old listings; phase 6 doc heads.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source bf819d5b9b2c06af7465304056526ad68935b75e (archive SHA-256 68634efa7ea985c3562823f964ede1970995c5ef7886a0e65cc1541fa05f7425); commits since the live backend:

- bf819d5b docs: phase 6 inventory: stock-push branch rebased and green
- 5b25a289 feat: ops-health counts late line matches per marketplace (24h)

## Exact-source validation

Home VM validation passed from 2026-12-15T17:00:34Z to 2026-12-15T17:12:34Z (12 min) with check plan proof=true, browser=functional. Phases: install 48s, source 220s, proof-standard-a 385s, backend-scripts 403s, proof-standard-b 406s, proof-recovery 443s, local-stack 452s, proof-inventory 0s. Backend units: 5411 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T165951Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:ae2439bff928ce3a1ab7059e36ed5531af4202712d17f50af219c58d7eefcac8
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:dc49c111b1d0056e09e2426a6cd9cd5d45f103b4614d8018e006192ca0b0f8bc (9f2a1c5418f2427769a513fb74c4c303ecec9ee0), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T17:16:18Z; live verification pending.

## Verified completion

At 2026-12-15T17:18:53Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ae2439bff928ce3a1ab7059e36ed5531af4202712d17f50af219c58d7eefcac8, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T17:19:07Z three consecutive uncached checks confirmed the exact backend and storefront identities.
