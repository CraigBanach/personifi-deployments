# One-off release: Release drain waits only for Cardmarket listing writes, not reads; To-do drops stale late-batch and shipped-by-hand items; To-do names CardTrader Zero sales that could not hold their cards; ops-health lists urgent To-do items

One card (PKM-TWM-130) relisted after a slot rotation failed every hourly native eBay run since 9 Dec 01:02; no creations, daily batch missing

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 065226fb2694d12640ef37a3ea69f47f6789d952 (archive SHA-256 f285d360186bcb290a730123cc12df50155637c5be55eb1daa063450db3b2469); commits since the live backend:

- 065226fb feat: ops-health adds urgent To-do titles, review count and failing sources
- 09d36a29 test: Cardmarket drain proofs use a listing write where a job must block
- 28e6f17f feat: To-do names CardTrader Zero sales that could not hold their cards
- 88c6c89a fix: To-do drops two stale items: late eBay batch, order shipped by hand
- 345584f7 fix: release drain no longer waits for read-only Cardmarket worker jobs
- 7555c943 docs: CardTrader orders column reads new
- 4de4a1ec docs: CardTrader orders switched 13 Dec; old checks reviewed; removal gate

## Exact-source validation

Home VM validation passed from 2026-12-13T09:18:31Z to 2026-12-13T09:44:11Z (26 min) with check plan proof=true, browser=full. Phases: install 51s, source 369s, local-stack 535s, backend-scripts 319s, proof-standard-a 258s, proof-standard-b 250s, proof-recovery 287s, proof-inventory 0s. Backend units: 5403 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261213T091750Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:5270b99317e29a5b147341cc4564e9cdbac8282c8810e2fad05f41213ff92759
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:662eac7a42bdd8896d2fff7ea51e050a378a05bcbad5c53182e30d0ce33187cd (f19e5498cee57dc23b826c5599ce02f616bf0fed), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-13T09:48:41Z; live verification pending.

## Verified completion

At 2026-12-13T09:51:14Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:5270b99317e29a5b147341cc4564e9cdbac8282c8810e2fad05f41213ff92759, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-13T09:51:29Z three consecutive uncached checks confirmed the exact backend and storefront identities.
