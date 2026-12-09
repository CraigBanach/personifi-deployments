# One-off release: List stock entry points, CardTrader Zero sales waiting, eBay plan pins, eBay orders not posted to-do

Phase 5 List stock; CardTrader switch timing; eBay late dispatch had no alert

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 78e04e9f38f744c8642d7c1fa833fa2b72b2484d (archive SHA-256 9960aadcb57719868cf80f8ff8abec6140c7e62e95f11cab7c866805b743b115); commits since the live backend:

- 78e04e9f feat: to-do for eBay orders paid two days ago with no shipment
- d2c3f8dc feat: eBay daily plan records its pins, all kept
- db7e05c3 feat: CardTrader orders panel says whether old-code Zero sales wait for a batch
- ff62d859 feat: List stock shows the three ways new stock comes in

## Exact-source validation

Home VM validation passed from 2026-12-09T19:20:59Z to 2026-12-09T19:47:37Z (27 min) with check plan proof=true, browser=functional. Phases: install 52s, source 405s, local-stack 509s, backend-scripts 289s, proof-standard-a 277s, proof-standard-b 263s, proof-recovery 308s, proof-inventory 0s. Backend units: 5389 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T192020Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:6654cd0f196a8a7d1af32e75a2011d5038765f249fdcd745188d8d9e696d8374
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e64c3525f6ae03529e699533340978e1158b05d0cacbca8e0d6eae1049520b77 (7602f6964b5fd416827b1ab9345d675696ffd44f), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T19:52:54Z; live verification pending.

## Verified completion

At 2026-12-09T19:57:33Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6654cd0f196a8a7d1af32e75a2011d5038765f249fdcd745188d8d9e696d8374, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T19:58:15Z three consecutive uncached checks confirmed the exact backend and storefront identities.
