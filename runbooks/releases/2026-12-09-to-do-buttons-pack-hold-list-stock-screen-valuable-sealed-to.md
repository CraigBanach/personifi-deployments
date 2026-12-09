# One-off release: To-do buttons, Pack hold, List stock screen, valuable-sealed to-do, CardNexus status fix

Phase 5 To-do and List stock; stop packing eBay orders eBay says not to send; 346 CardNexus listings shown Not listed; dear sealed boxes on no marketplace

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 3718decc4dca02ff9515a863867b1a92b381a49b (archive SHA-256 316d0a4a89c08df69071a155a2b014c7de95b747c12803bfd241dc9250ecae83); commits since the live backend:

- 3718decc feat: CardTrader sealed matching uses a pack count stated in the title
- 597da53d test: stub the To-do button in the Actions page sandbox test
- 4bd7183a feat: to-do for valuable sealed products not set up on a marketplace
- 64825b39 fix: CardNexus listings carried over at the switch no longer read 'Not listed'
- 579b946a feat: List stock screen shows where in-stock items are listed
- 62d27ad8 feat: Pack screen says don't pack eBay orders being cancelled or refunded
- 0a35e8d2 feat: 'Retry now' button on the failed listing pushes to-do
- 0d7c7eea feat: to-dos carry a recommended button (phase 5 start)

## Exact-source validation

Home VM validation passed from 2026-12-09T15:12:07Z to 2026-12-09T15:38:10Z (26 min) with check plan proof=true, browser=functional. Phases: install 48s, source 388s, local-stack 493s, backend-scripts 282s, proof-standard-a 275s, proof-standard-b 260s, proof-recovery 307s, proof-inventory 0s. Backend units: 5353 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T151127Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:d177510137397a28a8f879cef46853aa09bc0c13967d022a9ce2a048315e9120
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e71863cc8bf314e52fad5ce53275078e03c02cc8c737661e7971f23678db8836 (73d5e951f573e887747962640e80e09e051d35fb), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T15:44:17Z; live verification pending.

## Verified completion

At 2026-12-09T15:47:37Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:d177510137397a28a8f879cef46853aa09bc0c13967d022a9ce2a048315e9120, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T15:48:08Z three consecutive uncached checks confirmed the exact backend and storefront identities.
