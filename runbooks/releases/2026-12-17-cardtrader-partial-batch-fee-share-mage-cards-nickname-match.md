# One-off release: CardTrader partial-batch fee share; Mage Cards nickname matching

Whole batch fee stored on a partial batch; first new-core batch Sun 20 Dec

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source d53aee7a89a9694ba31c0b19245eeb053e22b4bc (archive SHA-256 4fad7c3d4e5915669d4a310ebe25942c612280f0b2356ee228a48f9bdbedee20); commits since the live backend:

- d53aee7a Mage Cards: match a card by its real name, and re-read sets holding a card twice
- 69b8099d CardTrader: a partial Zero batch records only its lines' share of the fee

## Exact-source validation

Home VM validation passed from 2026-12-17T11:20:44Z to 2026-12-17T11:33:52Z (13 min) with check plan proof=true, browser=functional. Phases: install 52s, source 263s, proof-standard-a 388s, backend-scripts 407s, proof-standard-b 414s, proof-recovery 449s, local-stack 471s, proof-inventory 0s. Backend units: 5736 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T112004Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:f58747978aa4a184371455f3e43114aad10b0cf88b2659acc5e51b5a63ecd554
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:a4dfc626ea323c6f374ea1822fcf510f5ea73ef23f72f2e4e4c86418a57cd0e5 (1e072849107f3d753e0871b6e859dc10bbcd7369), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T11:36:07Z; live verification pending.

## Verified completion

At 2026-12-17T11:37:47Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f58747978aa4a184371455f3e43114aad10b0cf88b2659acc5e51b5a63ecd554, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T11:38:25Z three consecutive uncached checks confirmed the exact backend and storefront identities.
