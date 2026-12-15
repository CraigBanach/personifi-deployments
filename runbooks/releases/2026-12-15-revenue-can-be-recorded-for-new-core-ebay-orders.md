# One-off release: Revenue can be recorded for new-core eBay orders

Profit-page revenue recording refused every new-core order, so new-core eBay dispatches could never count. Accepted now when the import row is clean (paid, no problem) and the captured payment equals the total. Soft-deleted refunds no longer mark an order as an anomaly.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source e02d914c4fb7dda042efc0118050df95a9cb0cb9 (archive SHA-256 c5fc6b6a8e84608b26fbf01b93aad80a908f6a66b0cbef768783fe531c76fe4b); commits since the live backend:

- e02d914c feat: revenue can be recorded for new-core eBay orders; a removed refund is no anomaly

## Exact-source validation

Home VM validation passed from 2026-12-15T21:52:31Z to 2026-12-15T22:04:43Z (12 min) with check plan proof=true, browser=functional. Phases: install 51s, source 227s, proof-standard-a 393s, proof-standard-b 406s, backend-scripts 411s, proof-recovery 443s, local-stack 453s, proof-inventory 0s. Backend units: 5426 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T215151Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:050f7406f2cbd8b2e35145fd959b54f722a5e9cd737aa49b519fa0c3dc1c516e
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:a5d16076d94e4ac450f987ef85ae347578dc6ced0ea63d7c1ff912c9a8de0ac0 (6310e4ea18db5a86c54c89896e2f44e68ade3f34), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T22:06:57Z; live verification pending.

## Verified completion

At 2026-12-15T22:08:28Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:050f7406f2cbd8b2e35145fd959b54f722a5e9cd737aa49b519fa0c3dc1c516e, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T22:08:44Z three consecutive uncached checks confirmed the exact backend and storefront identities.
