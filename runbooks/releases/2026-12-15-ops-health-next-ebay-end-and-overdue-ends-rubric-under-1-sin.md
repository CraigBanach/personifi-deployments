# One-off release: Ops health: next eBay end and overdue ends; rubric under-£1 singles last

Ops health shows when the next planned eBay end opens and counts ends past their renewal; includes d5a48fdf (eBay plan ranks singles under £1 last, unsold -30 by day 60, backtest script).

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 0955e121c0acc282cebe6f9ec3f26ee99eff4dc0 (archive SHA-256 5bbf3e7aa0428594945b9f676d72f270342ed762f7497161d20101c4a1c96b97); commits since the live backend:

- 0955e121 feat: ops health shows when the next eBay end opens and any overdue ones
- d5a48fdf feat: eBay plan ranks singles under £1 last; unsold -30 by day 60; ranking backtest script
- 244fab6f docs: phase 6 inventory: all five branches rebased and green on 15 Dec main

## Exact-source validation

Home VM validation passed from 2026-12-15T13:26:29Z to 2026-12-15T13:38:39Z (12 min) with check plan proof=true, browser=functional. Phases: install 49s, source 224s, proof-standard-a 387s, proof-standard-b 405s, backend-scripts 412s, proof-recovery 440s, local-stack 456s, proof-inventory 0s. Backend units: 5405 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T132549Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:fb1bb020e14d385c3430b7e0fd76d4b2c1c6b0cfddcd94d184edecbeacf70328
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:310b94bf321ba29b294f2da95ae1f7072fe5a05ce5508c3eb90f6ab8e8be9bde (90aed6cb61d07781fe738250310dc06d418b581d), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T13:40:52Z; live verification pending.

## Verified completion

At 2026-12-15T13:43:18Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fb1bb020e14d385c3430b7e0fd76d4b2c1c6b0cfddcd94d184edecbeacf70328, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T13:43:40Z three consecutive uncached checks confirmed the exact backend and storefront identities.
