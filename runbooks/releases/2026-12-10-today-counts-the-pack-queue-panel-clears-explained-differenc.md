# One-off release: Today counts the Pack queue; panel clears explained differences; cancelled lines marked at creation; dead CT code removed

Today showed 2 to pack where Pack shows 7; CardTrader switch readiness

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 881a734d3aee4e31588851af4d69330abe00d6fb (archive SHA-256 dcb4a6b09dac7cd53c5fca83579e567feb2bd175800ccd97ca9e4983a47aaa2e); commits since the live backend:

- 881a734d feat: Today and the daily summary count the Pack queue; Today links to Pack and List stock
- fdfe5f61 docs: restore file names in the CardTrader phase 6 inventory
- 31756923 docs: phase 6 inventory of the old CardTrader order code
- e41e6921 chore: remove dead CardTrader ordinary-order financial preparation
- a507e097 fix: new core marks lines already cancelled when it first creates the order
- 7d2f1eaf fix: switch panel counts an explained order difference as cleared

## Exact-source validation

Home VM validation passed from 2026-12-10T02:01:38Z to 2026-12-10T02:29:14Z (28 min) with check plan proof=true, browser=functional. Phases: install 80s, source 416s, local-stack 525s, backend-scripts 294s, proof-standard-a 281s, proof-standard-b 269s, proof-recovery 312s, proof-inventory 0s. Backend units: 5396 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 633 passed exactly once (265 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261210T020056Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:12e1a3c1f408d54c26d1f13fa0cd2941846a732358e9ee790d08bdf3539d2724
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7b6974c3375cd602d77d66b521f45f8115f262d3a99bfa7ad673b1cb82ec9cbf (ef0ec64b36ce8cbd3612e1e292bc9299a8b61728), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-10T02:34:46Z; live verification pending.

## Verified completion

At 2026-12-10T02:37:31Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:12e1a3c1f408d54c26d1f13fa0cd2941846a732358e9ee790d08bdf3539d2724, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-10T02:38:08Z three consecutive uncached checks confirmed the exact backend and storefront identities.
