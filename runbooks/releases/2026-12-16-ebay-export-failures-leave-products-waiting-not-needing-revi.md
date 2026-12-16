# One-off release: eBay export failures leave products waiting, not needing review

When the eBay account export cannot be read, 237 products were shown as Needs review though nothing was wrong with them; they now wait and retry.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source f0d338660951b40fff84d655fa2f665b821aeb77 (archive SHA-256 81c998718389fff72b0f16ef82064e0ec486adaba7f7b2e9adae351d3595edf5); commits since the live backend:

- f0d33866 fix(ebay): a failed account export leaves the product waiting, not needing review

## Exact-source validation

Home VM validation passed from 2026-12-16T09:30:00Z to 2026-12-16T09:42:16Z (12 min) with check plan proof=true, browser=functional. Phases: install 53s, source 226s, proof-standard-a 390s, proof-standard-b 407s, backend-scripts 420s, proof-recovery 441s, local-stack 457s, proof-inventory 0s. Backend units: 5446 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T092916Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:1e403fded764d73ab64fbaf12d05068131f46f15f21571b06a024948f4a9cd1c
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6edafa1b21e493301ee7acdbb46f913efc956f1061e9fccaa66140ac7d59d504 (9842c1c8f2d810d76baaf39e13e2e5d629539697), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T09:44:19Z; live verification pending.

## Verified completion

At 2026-12-16T09:46:36Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1e403fded764d73ab64fbaf12d05068131f46f15f21571b06a024948f4a9cd1c, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T09:47:07Z three consecutive uncached checks confirmed the exact backend and storefront identities.
