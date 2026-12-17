# One-off release: Purchases: price history and collection buying report

Requested by the auctions session; one migration, new job product-price-history

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source c7a62da55733f71c17dff3bd474f3e314b8f0681 (archive SHA-256 7bd621e94478c89057c6db12b0ea795187df4a8fb8292e58aae254753a3bcb8d); commits since the live backend:

- c7a62da5 fix(purchases): buying report leaves out orders placed before the card was listed
- 17805fd8 feat(purchases): keep price history and report how collection buys pay off

## Exact-source validation

Home VM validation passed from 2026-12-17T11:46:46Z to 2026-12-17T11:59:17Z (13 min) with check plan proof=true, browser=functional. Phases: install 50s, source 237s, proof-standard-a 383s, backend-scripts 410s, proof-standard-b 414s, proof-recovery 447s, local-stack 464s, proof-inventory 0s. Backend units: 5737 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T114604Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:231ebfec300f5833a34728c931499b3213be5cf5a1ba600d3d13ecffdccf3a8f
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f58747978aa4a184371455f3e43114aad10b0cf88b2659acc5e51b5a63ecd554 (d53aee7a89a9694ba31c0b19245eeb053e22b4bc), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). This release includes migrations (apps/backend/src/modules/purchasing/migrations/Migration20261217124500.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T12:01:37Z; live verification pending.

## Verified completion

At 2026-12-17T12:04:28Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:231ebfec300f5833a34728c931499b3213be5cf5a1ba600d3d13ecffdccf3a8f, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T12:04:56Z three consecutive uncached checks confirmed the exact backend and storefront identities.
