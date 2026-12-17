# One-off release: eBay plan card: say how many kept listings can't be ended

cannot_end keeps were hidden inside keep N

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source c219c4fca5a5d7583f1c9b35c697751d39e1a457 (archive SHA-256 969f4ddad81333e5362c1892d977198d09043b25a4c17bcefbe914f66e161779); commits since the live backend:

- c219c4fc eBay plan card: say how many kept listings can't be ended
- 4cbeac91 docs: CardNexus removal green; attachment settlement branch current with main
- 461af691 docs: six phase 6 branches are already on main; two removals remain besides the ready three
- 421284d9 docs: CardTrader orders removal proof green; phase6-ebay-orders already on main
- 864391dd docs: phase 6 removal branches ready to merge and what each waits on

## Exact-source validation

Home VM validation passed from 2026-12-17T14:06:59Z to 2026-12-17T14:19:53Z (13 min) with check plan proof=true, browser=functional. Phases: install 52s, source 253s, proof-standard-a 390s, backend-scripts 417s, proof-standard-b 419s, proof-recovery 457s, local-stack 469s, proof-inventory 0s. Backend units: 5737 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T140618Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:7b702c70474e78c941b5ec772a524a9cfb86f7dddb7039a4bad4cdbc7d068bd1
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c93c5deaeb5c4357f3780340f4674db2b9a5931d6824c8fe928747cd82e20891 (cc87abcfa52ffbd5bb45a7107d0cc4a57bd40fbb), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T14:21:52Z; live verification pending.

## Verified completion

At 2026-12-17T14:23:43Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7b702c70474e78c941b5ec772a524a9cfb86f7dddb7039a4bad4cdbc7d068bd1, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T14:24:09Z three consecutive uncached checks confirmed the exact backend and storefront identities.
