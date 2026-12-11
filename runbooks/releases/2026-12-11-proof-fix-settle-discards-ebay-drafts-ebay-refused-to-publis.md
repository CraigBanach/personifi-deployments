# One-off release: Proof fix; Settle discards eBay drafts eBay refused to publish; stuck withdrawals free listings; unlinked eBay sale reminder stays; CM repeat failures not relisted; overdue orders To-do

5 eBay creations stuck since Nov cannot settle; withdraw_not_applied left listings frozen; #345 reminder vanished on shipping; 90 CM cards fail again on relist

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 0139e30bad48be400d16e97eb340af6496b25609 (archive SHA-256 be198195946383856924e85870f65ef9f519f6d489160a063fc33067662c0689); commits since the live backend:

- 0139e30b test: multichannel proof covers withdrawals that never reached eBay
- 4a1d67d3 fix: Settle discards eBay drafts whose publish eBay answered with an error
- f8455819 feat: unlinked eBay sale stock reminder stays until the owner confirms
- a1e9b632 feat: Unconfirmed listings panel leaves out cards that failed again
- b140200a feat: To-do stops offering to relist Cardmarket cards that failed again
- c02ceaa9 fix: an eBay withdrawal that never reached eBay settles itself
- cf8ed566 fix: a withdrawal Settle finds never applied frees its listing again
- 50a26000 feat: To-do names orders left unshipped for over two weeks
- 683fdeca docs: phase 6 gate for removing the old eBay order flow

## Exact-source validation

Home VM validation passed from 2026-12-11T12:09:28Z to 2026-12-11T12:34:01Z (25 min) with check plan proof=true, browser=functional. Phases: install 50s, source 346s, local-stack 423s, backend-scripts 278s, proof-standard-a 261s, proof-standard-b 246s, proof-recovery 287s, proof-inventory 0s. Backend units: 5375 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261211T120848Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:6508dae35b5262fb0630805ae128f6ce4f17c45aee0fad0f2e9d54aaca1d6b0a
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:bf147d91f2ab4dfd25fe90fc64a15f5f4b53b865cfbc743bafa9d26d672d391a (a897a899a35eaa7046240cb46eea1146ec2eb86e), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-11T12:38:41Z; live verification pending.

## Verified completion

At 2026-12-11T12:41:32Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6508dae35b5262fb0630805ae128f6ce4f17c45aee0fad0f2e9d54aaca1d6b0a, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-11T12:42:00Z three consecutive uncached checks confirmed the exact backend and storefront identities.
