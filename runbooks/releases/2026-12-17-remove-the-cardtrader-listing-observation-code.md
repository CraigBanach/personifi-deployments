# One-off release: Remove the CardTrader listing observation code

Its job went in 82ebf982; the code had no other caller

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source d811bd45947620fa0bdab88e47d27f5b94521ee8 (archive SHA-256 5570a9b4ce0763e279b3cbbf65ad02ae8357a857fbc3eade6bb70cf3a62806e8); commits since the live backend:

- d811bd45 phase 6: remove the CardTrader listing observation code
- 93118924 docs: eBay execution plan does not assume the request builders are pure
- 7e7f7340 docs: plan for moving eBay listing execution onto the new core

## Exact-source validation

Home VM validation passed from 2026-12-17T08:05:13Z to 2026-12-17T08:19:39Z (14 min) with check plan proof=true, browser=functional. Phases: install 57s, source 270s, proof-standard-a 461s, backend-scripts 475s, proof-standard-b 493s, proof-recovery 524s, local-stack 538s, proof-inventory 0s. Backend units: 5725 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T080426Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c4d0b1e0a54fb6b61eb8563568972be7299ed3362b9c1091863ebcf1ea315cd8
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:a602f38ec6263fd394391e7eb5f7b548c23ebd06d41e4af887522caf41c282d9 (2c954a38c6d66c00224890894dc8d552aeb68d2a), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T08:21:51Z; live verification pending.

## Verified completion

At 2026-12-17T08:23:59Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c4d0b1e0a54fb6b61eb8563568972be7299ed3362b9c1091863ebcf1ea315cd8, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T08:24:39Z three consecutive uncached checks confirmed the exact backend and storefront identities.
