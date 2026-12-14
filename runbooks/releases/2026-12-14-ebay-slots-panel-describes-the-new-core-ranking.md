# One-off release: eBay slots panel describes the new-core ranking

Channels eBay listing slots panel still described the old score out of 95 and offered the renewal head start the new core ignores (listings on new core since 13 Dec). Text now states the new ranking; head start field dropped, stored value untouched. Also the phase 6 inventory doc update.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 4552b5bd6b1d3ab11df72c2c7a5f822d85d24b78 (archive SHA-256 f246824a2fbdf7bd29a18ee5e3464c646ed85f84cfd105d63f5f1d5867be3997); commits since the live backend:

- 4552b5bd fix: eBay listing slots panel describes the new-core ranking
- 86740415 docs: phase 6 inventory follows the 13 Dec switches

## Exact-source validation

Home VM validation passed from 2026-12-14T10:08:13Z to 2026-12-14T10:17:28Z (9 min) with check plan proof=false, browser=checkout. Phases: install 49s, source 223s, local-stack 197s, backend-scripts 283s. Backend units: 5341 passed, 0 failed. Browser results: stateful 27, zero unexpected and zero flaky. Not required by the change plan

Not run, by the change plan: multichannel stock proof (no backend runtime change); non-checkout browser specs (no backend or storefront change); cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T100733Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:28d2e61ace05dbd3ba5bf07569782562a8f91af3e96cd666bb43d4563c692242
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:daa95e3871149e64fda417cbce506c40fd5755bed7fe144aac078b6334a87691 (6b01cb7db0498b8caca37815cba9093e14aaf653), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T10:19:27Z; live verification pending.

## Verified completion

At 2026-12-14T10:21:22Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:28d2e61ace05dbd3ba5bf07569782562a8f91af3e96cd666bb43d4563c692242, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T10:21:45Z three consecutive uncached checks confirmed the exact backend and storefront identities.
