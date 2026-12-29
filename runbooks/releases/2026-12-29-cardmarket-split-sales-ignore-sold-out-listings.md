# One-off release: Cardmarket split sales: ignore sold-out listings

Order 443 (Cardmarket 1322597174) left two Slowpokes unlinked and unreserved because a listing that sold out on 11 December still counted as a possible source of the sale.

Owner approval: "Never wait for my go (owner standing rule, 13 Dec 2026)". Exact main source 235ad88a69f6d7bd6030cba58ca9d87fa69ca4d6 (archive SHA-256 1c73b5a6fb60a5c4db5cae774e8316a25ae3be1bda1304c056c54ca48f350c74); commits since the live backend:

- 235ad88a fix(cardmarket): a sold-out listing no longer blocks matching a split sale (#443)

## Exact-source validation

Home VM validation passed from 2026-12-29T10:12:18Z to 2026-12-29T10:25:34Z (13 min) with check plan proof=true, browser=functional. Phases: install 52s, source 256s, proof-standard-a 390s, proof-recovery 415s, proof-standard-b 423s, backend-scripts 426s, local-stack 487s, proof-inventory 0s. Backend units: 5762 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261229T101135Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:3a3977c749d05c65dd10fa470b1a4006172d89d77bbe900c79ec4dcdc1249f7d
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:cf0098c1cfffcefdf5a50270895d712f8cf2ec18687c75f622ad745010d7aa14 (893fc0285feba4e4509266782ddea3f2feaca59c), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (cc3ec72a0b652fd12c979038f6caa2df9e0a8c6e). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-29T15:56:48Z; live verification pending.

## Verified completion

At 2026-12-29T15:58:34Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3a3977c749d05c65dd10fa470b1a4006172d89d77bbe900c79ec4dcdc1249f7d, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-29T15:59:06Z three consecutive uncached checks confirmed the exact backend and storefront identities.
