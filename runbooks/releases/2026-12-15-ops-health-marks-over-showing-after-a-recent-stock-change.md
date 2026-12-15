# One-off release: Ops health marks over-showing after a recent stock change

Ops health marks over-showing listings whose shop stock changed in the last 5 minutes (a sale before the push lands), so stuck over-showing stands out.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 90aed6cb61d07781fe738250310dc06d418b581d (archive SHA-256 ca6b5b6b58db2697b60a5b5adcc06965edb976b9d28c443f516e75098293853a); commits since the live backend:

- 90aed6cb feat: ops health marks over-showing that follows a stock change in the last 5 minutes
- be42bc97 feat: eBay plan rubric: sales curve half log, half straight (owner, 15 Dec)
- 90539e65 feat: eBay plan rubric: sales points 10 at £1 to 100 at £1,000 (owner, 15 Dec)
- a628459d feat: eBay plan rubric: logarithmic sales points, 50 at £1,000 (owner, 15 Dec)
- 2d7b5eab feat: eBay plan rubric: sales value in 13 steps up to 50 (owner, 15 Dec)
- b3f36d4d feat: eBay plan rubric: eBay sales count double, other sales half; foreign graded -5 (owner, 15 Dec)
- 2b17ecea feat: eBay plan unsold penalty ramps evenly to -120 over two years (owner, 15 Dec)
- 1ec8ffce feat: eBay plan rubric: faster unsold ramp, de-listed penalty, no dear-end hold
- d351372e fix: foreign singles lose 10 rubric points (owner, 15 Dec)
- c424780f feat: eBay listing plan ranks by a points rubric fed by best sellers
- cadd5c61 chore: home-check waits while a release Validate/build runs

## Exact-source validation

Home VM validation passed from 2026-12-15T12:51:57Z to 2026-12-15T13:04:13Z (12 min) with check plan proof=true, browser=functional. Phases: install 50s, source 226s, proof-standard-a 397s, proof-standard-b 409s, backend-scripts 417s, proof-recovery 449s, local-stack 460s, proof-inventory 0s. Backend units: 5404 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T125117Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:310b94bf321ba29b294f2da95ae1f7072fe5a05ce5508c3eb90f6ab8e8be9bde
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1ab1ef2845204f1e02b44bd03b7779c4bef81fcb631f59140aaf58a315f29f11 (67da5a5441830c2c0ee249dc22c7be2fc89420d8), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T13:06:16Z; live verification pending.

## Verified completion

At 2026-12-15T13:08:28Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:310b94bf321ba29b294f2da95ae1f7072fe5a05ce5508c3eb90f6ab8e8be9bde, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T13:09:04Z three consecutive uncached checks confirmed the exact backend and storefront identities.
