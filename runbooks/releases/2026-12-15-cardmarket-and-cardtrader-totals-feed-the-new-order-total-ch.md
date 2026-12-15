# One-off release: Cardmarket and CardTrader totals feed the new-order total check

New Cardmarket orders compare their total (items, postage, insurance, VAT); CardTrader orders compare seller_total when the whole order is taken. A difference is flagged for review; the order is still created.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 6310e4ea18db5a86c54c89896e2f44e68ade3f34 (archive SHA-256 f148d255ca39a7279056cca04db4c791bfdffb6bb3f906ddce78ada99a68a024); commits since the live backend:

- 6310e4ea feat: CardTrader orders pass their total for the new-order total check
- 524cb484 feat: Cardmarket orders pass their total for the new-order total check

## Exact-source validation

Home VM validation passed from 2026-12-15T21:33:51Z to 2026-12-15T21:46:08Z (12 min) with check plan proof=true, browser=functional. Phases: install 55s, source 227s, proof-standard-a 391s, proof-standard-b 407s, backend-scripts 410s, proof-recovery 446s, local-stack 455s, proof-inventory 0s. Backend units: 5423 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T213310Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:a5d16076d94e4ac450f987ef85ae347578dc6ced0ea63d7c1ff912c9a8de0ac0
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:4c14468f9e29523f7ab32c5701da1accc13b6e02bcab3ef8047790e5eacac3fc (339bd45df144e5f03b066a391c654377fa878634), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T21:48:09Z; live verification pending.

## Verified completion

At 2026-12-15T21:50:06Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:a5d16076d94e4ac450f987ef85ae347578dc6ced0ea63d7c1ff912c9a8de0ac0, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T21:50:27Z three consecutive uncached checks confirmed the exact backend and storefront identities.
