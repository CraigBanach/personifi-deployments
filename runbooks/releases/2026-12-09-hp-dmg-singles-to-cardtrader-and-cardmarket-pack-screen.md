# One-off release: HP/DMG singles to CardTrader and Cardmarket; Pack screen

61 heavily played/damaged singles were never listed; Pack queue screen

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 5fd67a22b064e990ae3a1a2ce25bec2fa7af5f2f (archive SHA-256 a251e075824375a5c2d83301d440018e9f9388bf726a2155cae028961c147c53); commits since the live backend:

- 5fd67a22 fix: list heavily played and damaged singles on CardTrader and Cardmarket
- 4adb9082 feat: Pack screen lists each order's items
- 8b94699f fix: Pack queue treats items marked delivered by hand as done
- dcdaaa31 feat: Pack screen, one queue of every open order by step

## Exact-source validation

Home VM validation passed from 2026-12-09T12:48:22Z to 2026-12-09T13:12:59Z (25 min) with check plan proof=true, browser=functional. Phases: install 49s, source 342s, local-stack 432s, backend-scripts 279s, proof-standard-a 263s, proof-standard-b 252s, proof-recovery 288s, proof-inventory 0s. Backend units: 5320 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T124739Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:20f8ece54d5678f959d541809dc1994b57cec3e24e1e31b77b0244bcc0bb25cb
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b4496bced581a690c5b3659e72af0b0f91a843238c2966e3549a847fb1608acd (c3e602d8381266318170f6691d32d1a429a97c94), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T13:18:47Z; live verification pending.

## Verified completion

At 2026-12-09T13:21:38Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:20f8ece54d5678f959d541809dc1994b57cec3e24e1e31b77b0244bcc0bb25cb, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T13:22:06Z three consecutive uncached checks confirmed the exact backend and storefront identities.
