# One-off release: Products can be broken up into what they contain

The owner asked for cases, booster boxes and gift bundles to be breakable into the products inside them, with contents on sale while still sealed and breaking up possible during a pick run. Adds five new tables; no existing table changes. Also carries oversold alert fix 826c5d1a.

Owner approval: "Yes (owner, 29 Dec 2026, asked whether to build c8cdb704 and release it to the live shop, including the five new database tables and the oversold alert fix, if Validate passes)". Exact main source c8cdb7046f414a87acefda29e38de842ef9f663e (archive SHA-256 5fb189aa6dbe96c2ffdcf0c077af3cbd574be128aa879d5b9ac5c787e7b6d86b); commits since the live backend:

- c8cdb704 test(stock): stock-locations responses now include inside_quantity
- 826c5d1a fix(alerts): no oversold email while an order is being fulfilled; link to the problem
- 31cf64c6 feat(stock): products can be broken up into what they contain

## Exact-source validation

Home VM validation passed from 2026-12-29T23:17:37Z to 2026-12-29T23:30:36Z (13 min) with check plan proof=true, browser=functional. Phases: install 54s, source 247s, proof-standard-a 383s, proof-recovery 403s, backend-scripts 419s, proof-standard-b 419s, local-stack 477s, proof-inventory 0s. Backend units: 5800 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261229T231654Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:372b6f5a9f0ba17ba72185ebae9dcaa8a2178355a1ec8dd751f5d4df2badc3b1
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:8d2abadb5dab950503bf15dadd83228e602dcca78692ebe56511de0e805b9560 (7681f182625bcf5db2c397890ef8b7dd0d4abe62), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (cc3ec72a0b652fd12c979038f6caa2df9e0a8c6e). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261229234710BreakUps.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-29T23:32:39Z; live verification pending.

## Verified completion

At 2026-12-29T23:34:58Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:372b6f5a9f0ba17ba72185ebae9dcaa8a2178355a1ec8dd751f5d4df2badc3b1, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-29T23:35:27Z three consecutive uncached checks confirmed the exact backend and storefront identities.
