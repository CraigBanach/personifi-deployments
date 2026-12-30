# One-off release: Yu-Gi-Oh! singles can be imported from SortSwift for the website and eBay

The shop could only import Pokemon and Magic singles. Yu-Gi-Oh! singles now import with rarity and edition kept apart; nothing shows in the shop until the first import.

Owner approval: "Owner in chat, 30 Dec 2026: 'Get the singles bundled with the next release' and 'Release'". Exact main source d56b1d318a8fce0fc313f8f7508fa18e3b2de6dd (archive SHA-256 98dab7bb74bd75f02f10cf4c06e00eb820de9ff4adbc0d8f1aed45cb8fc57c7d); commits since the live backend:

- d56b1d31 feat(yugioh): import Yu-Gi-Oh! singles from SortSwift for the website and eBay

## Exact-source validation

Home VM validation passed from 2026-12-30T12:46:43Z to 2026-12-30T13:01:33Z (15 min) with check plan proof=true, browser=full. Phases: install 52s, source 251s, proof-standard-a 407s, proof-recovery 426s, backend-scripts 438s, proof-standard-b 444s, local-stack 585s, proof-inventory 0s. Backend units: 5886 passed, 0 failed. Browser results: stateful 41, readonly 112, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261230T124559Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:fa1c939866bc9c025edba29073ca98a5fe4fccc434ce7aa6cd8599651f1ba093
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:6f37f66212365c928f28c9e8ffb6876bf37806f6647642d70f7e0f22aff54d46

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:2785ae5c52e4b6b4e512a6926a753e3c4f371002bb72b45a72bace2faf0c285a (3e0e04ead0fac4f842fe7362e30cc24f7de5d26d), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:ea6d4816ccfd2f9896139a361a3646f972d1a0f27f500638ff7a55a037342e54 (3e0e04ead0fac4f842fe7362e30cc24f7de5d26d). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-30T13:04:51Z; live verification pending.

## Verified completion

At 2026-12-30T13:07:39Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fa1c939866bc9c025edba29073ca98a5fe4fccc434ce7aa6cd8599651f1ba093, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:6f37f66212365c928f28c9e8ffb6876bf37806f6647642d70f7e0f22aff54d46; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-30T13:08:10Z three consecutive uncached checks confirmed the exact backend and storefront identities.
