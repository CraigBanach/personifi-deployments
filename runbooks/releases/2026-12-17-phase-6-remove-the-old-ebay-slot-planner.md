# One-off release: Phase 6: remove the old eBay slot planner

Owner approved 17 Dec; new core decides eBay listings since 13 Dec; checks green

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source c6306b750224180844514b649cbddb24393891a0 (archive SHA-256 08d90ac1c6adee8f3ce9122b5f8fc8696a41376ce6cfed08a396c5e0c4116948); commits since the live backend:

- c6306b75 Merge remote-tracking branch 'origin/main' into phase6-planner-r3
- 04bd8756 docs: phase 6 owner decisions and removal merge order (17 Dec)
- df499592 test: To-do has 43 sources with the CardNexus and planner removals both in
- 197919e2 Merge branch 'phase6-cardnexus' into phase6-planner-r3
- c28e82c8 Merge remote-tracking branch 'origin/main' into phase6-planner-r3
- 6c87d3c8 test: switched-on plan record follows the rubric's ranking
- 5fa79ecc test: switched-on plan record includes the linked-listing summary
- 590214fc refactor: no old-planner wording or fields left in eBay listing screens
- f75b195c docs: eBay listing plan comments follow the old planner's removal
- 5b939669 refactor: remove the eBay old/new listing plan comparison (phase 6)
- 3100739a refactor: remove the old eBay slot scoring planner (phase 6)
- 3db93eba refactor: switched-on eBay slot plan skips the old scoring
- 8a7af336 refactor: remove the eBay listing plan shadow and To-do's switch-ready item
- 30ccd500 refactor: switched-on eBay listings skip the old shortlist and dear-end guard

## Exact-source validation

Home VM validation passed from 2026-12-17T23:14:50Z to 2026-12-17T23:28:53Z (14 min) with check plan proof=true, browser=functional. Phases: install 55s, source 262s, proof-standard-a 435s, backend-scripts 455s, proof-standard-b 472s, proof-recovery 509s, local-stack 526s, proof-inventory 0s. Backend units: 5711 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T231411Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c41dde99a01ea5f3c660880fd89d7d4f71c66cdd9aa793109f1b92228357d233
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:dff6e0596ec3ddc8d0c8f5ed6b758c1b45f2f1c0cf5fd4836064317dbd6da07e (aebf242804ef8fe6e569895cdb04283f18d91e7f), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (4bd323fa9b34398b2e4735343d8bfeb8a68e4560). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T23:30:48Z; live verification pending.

## Verified completion

At 2026-12-17T23:32:57Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c41dde99a01ea5f3c660880fd89d7d4f71c66cdd9aa793109f1b92228357d233, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T23:33:36Z three consecutive uncached checks confirmed the exact backend and storefront identities.
