# One-off release: To-do: CardTrader orders switch window after the Zero batch; Zero-waiting count matches the switch; ops-health script in the image

One card (PKM-TWM-130) relisted after a slot rotation failed every hourly native eBay run since 9 Dec 01:02; no creations, daily batch missing

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 0589a403dfce193a29405b7a74f03f539527c09a (archive SHA-256 418b2a00cdefd552504472cd6a847ec0e4b640ef4362140ad402bb50b2e09660); commits since the live backend:

- 0589a403 fix: ops-health counts orders the marketplace shows open, not Medusa 'pending'
- a74b9cdc feat: ops-health script ships in the image (survives box reboots)
- 5ea0bd1f fix: CardTrader 'Zero sales waiting' ignores stale sales, as the switch button does
- 43f9e6d5 feat: To-do says when the CardTrader orders switch can go on without splitting a Zero batch

## Exact-source validation

Home VM validation passed from 2026-12-13T07:27:30Z to 2026-12-13T07:57:46Z (30 min) with check plan proof=true, browser=full. Phases: install 56s, source 634s, local-stack 759s, backend-scripts 296s, proof-standard-a 270s, proof-standard-b 253s, proof-recovery 304s, proof-inventory 0s. Backend units: 5395 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261213T072646Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:49de79d7b6c0f390c397f5bba18709fe8f70cf8420b5f19a37185e1881e42d9f
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:94df41067867f1e86343f2f75026fdc7ea92dcc1f10c9040c6427160dc5b3d5b (75c1470c2c46f641725cf6654c90cf395de4d151), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-13T08:02:10Z; live verification pending.

## Verified completion

At 2026-12-13T08:18:30Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:49de79d7b6c0f390c397f5bba18709fe8f70cf8420b5f19a37185e1881e42d9f, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-13T08:19:10Z three consecutive uncached checks confirmed the exact backend and storefront identities.
