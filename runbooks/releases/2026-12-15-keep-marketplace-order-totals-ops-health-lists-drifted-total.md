# One-off release: Keep marketplace order totals; ops health lists drifted totals

marketplace_order keeps the marketplace total as each order is read (migration adds marketplace_total_minor); ops health order_total_differs lists live orders whose Medusa total no longer matches it.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 9f5f66e9fdf0d567a54806cdc34f5869fa75098b (archive SHA-256 571de6dc648a482c9ee6563293c6a5d8531616a6d866918c64a4f82f4e5625de); commits since the live backend:

- 9f5f66e9 feat: keep each marketplace order's own total; ops health lists live orders whose Medusa total drifts from it

## Exact-source validation

Home VM validation passed from 2026-12-15T22:26:34Z to 2026-12-15T22:38:51Z (12 min) with check plan proof=true, browser=functional. Phases: install 51s, source 225s, proof-standard-a 398s, proof-standard-b 418s, backend-scripts 419s, proof-recovery 451s, local-stack 460s, proof-inventory 0s. Backend units: 5426 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T222555Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:6e1f9041154bb95dabead8cf4ca81bb98eafd0ce81389b4d834acf4d25523f6f
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:050f7406f2cbd8b2e35145fd959b54f722a5e9cd737aa49b519fa0c3dc1c516e (e02d914c4fb7dda042efc0118050df95a9cb0cb9), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261215230000MarketplaceOrderTotal.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T22:40:53Z; live verification pending.

## Verified completion

At 2026-12-15T22:44:16Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6e1f9041154bb95dabead8cf4ca81bb98eafd0ce81389b4d834acf4d25523f6f, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T22:44:42Z three consecutive uncached checks confirmed the exact backend and storefront identities.
