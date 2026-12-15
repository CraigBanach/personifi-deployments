# One-off release: Ops health shows eBay ends today; relist and foreign-single titles

Ops health reports today's planned eBay ends (ended, due, kept, failed); includes main commits 34276709 (relist replaces an ended old-publisher listing) and 9c60239f (foreign single language in eBay titles, ranker halves foreign singles).

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 67da5a5441830c2c0ee249dc22c7be2fc89420d8 (archive SHA-256 99d4b646b235f70bb10743feca82d6ee6f35bab4b45180fff4a48a48e3c1f1fe); commits since the live backend:

- 67da5a54 feat: ops health shows today's eBay ends (ended, due, kept, failed)
- bd350cc8 docs: phase 6 inventory: planner and shadows branches rebased 15 Dec
- 9c60239f feat: eBay titles name a foreign single's language; ranker halves foreign singles
- 34276709 fix: Relist replaces an ended eBay listing the old publisher made
- adc118ff docs: phase 6 inventory: stock-push branch rebased 15 Dec; linked lowers stay

## Exact-source validation

Home VM validation passed from 2026-12-15T12:04:25Z to 2026-12-15T12:26:09Z (22 min) with check plan proof=true, browser=functional. Phases: install 52s, source 753s, proof-standard-a 430s, proof-standard-b 449s, backend-scripts 451s, proof-recovery 487s, local-stack 499s, proof-inventory 0s. Backend units: 5403 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T120343Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:1ab1ef2845204f1e02b44bd03b7779c4bef81fcb631f59140aaf58a315f29f11
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:74afb1b8e49a26490aa3de4f9d8503b473a2042434d159399a1dfc21cbb686c4 (c9a3eda044ffe305e07ad77e9ebbf341659ef96b), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T12:27:59Z; live verification pending.

## Verified completion

At 2026-12-15T12:31:04Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1ab1ef2845204f1e02b44bd03b7779c4bef81fcb631f59140aaf58a315f29f11, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T12:31:19Z three consecutive uncached checks confirmed the exact backend and storefront identities.
