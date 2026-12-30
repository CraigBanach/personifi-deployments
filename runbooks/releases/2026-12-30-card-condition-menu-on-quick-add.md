# One-off release: Card condition menu on quick add

Cards in stock in several conditions show as one tile, with a menu to pick the condition and an explanation of each one. Product pages link to the same card in its other conditions.

Owner approval: "Yes (to building the condition menu as previewed, including the Damaged wording); Fix the One Gap (product page links to a card's other conditions)". Exact main source 97fbbf17eff824dffec0bf0b53bc6bfa75805869 (archive SHA-256 42f5dee7b422eef9d54ef5fa28337ea100d55b9d8b8c63e61778dc10a06bd66e); commits since the live backend:

- 97fbbf17 test(shop): the tile test covers cards in several conditions
- 1702c629 feat(shop): product pages link to the card's other conditions
- 875bd2ec feat(shop): one tile per card, with a quick-add menu for its conditions

## Exact-source validation

Home VM validation passed from 2026-12-30T13:24:57Z to 2026-12-30T13:39:59Z (15 min) with check plan proof=true, browser=full. Phases: install 54s, source 258s, proof-standard-a 405s, proof-recovery 423s, backend-scripts 433s, proof-standard-b 444s, local-stack 590s, proof-inventory 0s. Backend units: 5886 passed, 0 failed. Browser results: stateful 42, readonly 112, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261230T132414Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:1cb122375348ad77b65c4470b099c72250a595e24923d4767af7ef6c1f085e9d
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:317560696012826070217161de907d4e7a6087631debef97591fca1713dae5b9

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fa1c939866bc9c025edba29073ca98a5fe4fccc434ce7aa6cd8599651f1ba093 (d56b1d318a8fce0fc313f8f7508fa18e3b2de6dd), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:6f37f66212365c928f28c9e8ffb6876bf37806f6647642d70f7e0f22aff54d46 (d56b1d318a8fce0fc313f8f7508fa18e3b2de6dd). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-30T13:50:54Z; live verification pending.

## Verified completion

At 2026-12-30T13:53:13Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1cb122375348ad77b65c4470b099c72250a595e24923d4767af7ef6c1f085e9d, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:317560696012826070217161de907d4e7a6087631debef97591fca1713dae5b9; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-30T13:53:52Z three consecutive uncached checks confirmed the exact backend and storefront identities.
