# One-off release: Accept penny rounding on sealed purchases

Sealed purchase unit costs may now differ from the invoice total by up to 1p per unit, because postage does not always divide evenly. The purchase keeps the real invoice total. No migrations.

Owner approval: "Yes (28 Dec, in reply to: validate and build 7da8ecc9 on the home server, then release it to the live Free Splash backend?). 49ab89ab adds only a test update to 7da8ecc9.". Exact main source 49ab89ab8b9eadabe9c2636fccfe113df5eabe08 (archive SHA-256 000e393ea60195ff796853ffed55b0a2d827de367c7a854a687ac769d92a7faf); commits since the live backend:

- 49ab89ab test(purchasing): expect penny rounding on guided sealed purchases
- 7da8ecc9 feat(purchasing): accept penny rounding on sealed purchase costs

## Exact-source validation

Home VM validation passed from 2026-12-28T15:31:48Z to 2026-12-28T15:45:25Z (14 min) with check plan proof=true, browser=functional. Phases: install 63s, source 260s, proof-standard-a 406s, backend-scripts 420s, proof-recovery 427s, proof-standard-b 445s, local-stack 493s, proof-inventory 0s. Backend units: 5742 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261228T153106Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c18e557092f25f7b7b357ff7cfcdb9860ede13ea1ed21294cef3da2875873be0
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:56c68b27fb6b47c494f1b77a30221a956fa22d84727f307179af9894108f9eac (6a79d88dd7fb6f93521c610e12b4ef3810a2af8d), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (cc3ec72a0b652fd12c979038f6caa2df9e0a8c6e). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-28T15:48:40Z; live verification pending.

## Verified completion

At 2026-12-28T15:50:49Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c18e557092f25f7b7b357ff7cfcdb9860ede13ea1ed21294cef3da2875873be0, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-28T15:51:29Z three consecutive uncached checks confirmed the exact backend and storefront identities.
