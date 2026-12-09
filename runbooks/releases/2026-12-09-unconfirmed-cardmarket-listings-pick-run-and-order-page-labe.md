# One-off release: Unconfirmed Cardmarket listings, pick run and order page labels for new-core orders, eBay plan table

231 cards fenced off Cardmarket; #334/#335 shown as website orders; listing plan comparison visible

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 58a8e24ab1585f73f19634203351621d029eb216 (archive SHA-256 6ca9d38f2f643e9545b54ca6d43c0deaa55d843657910ac73423314f58843b2b); commits since the live backend:

- 58a8e24a feat: order page shows the marketplace order behind a new-core order
- 8c69b4ee fix: pick run shows the marketplace for orders the new core imported
- df75cb73 feat: eBay switch panel shows the last 7 daily listing plans side by side
- b807aae5 fix: Actions no longer asks to list unconfirmed Cardmarket cards by hand
- 2beb1621 feat: keep the worker's reason a Cardmarket listing went unverified
- b2d5da92 fix: unconfirmed Cardmarket listings match the finish, not just the product
- 99c05062 feat: Actions lists cards held off Cardmarket by unconfirmed listings
- b71bfb7b feat: let the owner release unconfirmed Cardmarket listings on evidence

## Exact-source validation

Home VM validation passed from 2026-12-09T13:24:24Z to 2026-12-09T13:49:05Z (25 min) with check plan proof=true, browser=functional. Phases: install 54s, source 341s, local-stack 433s, backend-scripts 286s, proof-standard-a 262s, proof-standard-b 249s, proof-recovery 287s, proof-inventory 0s. Backend units: 5334 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T132344Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:5bdb3cc2424f24c635e546b1d15f20297655b1c4539c1fb009b3b709cc8b72f9
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:20f8ece54d5678f959d541809dc1994b57cec3e24e1e31b77b0244bcc0bb25cb (5fd67a22b064e990ae3a1a2ce25bec2fa7af5f2f), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T13:53:58Z; live verification pending.

## Verified completion

At 2026-12-09T13:57:51Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:5bdb3cc2424f24c635e546b1d15f20297655b1c4539c1fb009b3b709cc8b72f9, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T13:58:18Z three consecutive uncached checks confirmed the exact backend and storefront identities.
