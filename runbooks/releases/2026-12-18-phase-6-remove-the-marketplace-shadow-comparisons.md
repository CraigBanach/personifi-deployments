# One-off release: Phase 6: remove the marketplace shadow comparisons

Owner approved 17 Dec; all stock and orders on the new core; checks green

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 27c1980695e07753e32e180eb51450af01a7d8d6 (archive SHA-256 d6062a77d07461d52f8a0e94211a1719896b7194d5658605b9a034f4d1436a54); commits since the live backend:

- 27c19806 Merge remote-tracking branch 'origin/main' into phase6-shadows-r3
- 0db45607 fix(prices): strip only the card's own finish from eBay search words
- 799c4a40 Merge commit 'c6306b75' into phase6-shadows-r3
- 9a763d6f Merge commit 'df499592' into phase6-shadows-r3
- d48bca26 test: To-do has 41 sources once the planner and shadows removals are both in
- aaa1cd8e refactor: remove the order comparison from the Status panel and its API (phase 6)
- c5d818dd refactor: remove the order comparisons and To-do's order-switch-ready item (phase 6)
- 41329cc1 refactor: remove the shadow stock comparison functions and their API (phase 6)
- ca2a0722 refactor: remove the marketplace shadow comparison job (phase 6)
- 4d4b60c6 test: switched-on plan record follows the rubric's ranking
- 40ab7edf test: switched-on plan record includes the linked-listing summary
- 82483904 refactor: no old-planner wording or fields left in eBay listing screens
- 66789a7b docs: eBay listing plan comments follow the old planner's removal
- d61fad45 refactor: remove the eBay old/new listing plan comparison (phase 6)
- 7e7dd00e refactor: remove the old eBay slot scoring planner (phase 6)
- ef8f3ff4 refactor: switched-on eBay slot plan skips the old scoring
- 8ce2670c refactor: remove the eBay listing plan shadow and To-do's switch-ready item
- f0bd53c2 refactor: switched-on eBay listings skip the old shortlist and dear-end guard

## Exact-source validation

Home VM validation passed from 2026-12-18T11:37:35Z to 2026-12-18T11:52:16Z (15 min) with check plan proof=true, browser=functional. Phases: install 52s, source 277s, proof-standard-a 460s, backend-scripts 476s, proof-standard-b 495s, proof-recovery 532s, local-stack 552s, proof-inventory 0s. Backend units: 5689 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261218T113653Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:364a4343e81f7df259f276ab64a268a9499feb3b7f20f5ae68b59f9553c1184e
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c41dde99a01ea5f3c660880fd89d7d4f71c66cdd9aa793109f1b92228357d233 (c6306b750224180844514b649cbddb24393891a0), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (4bd323fa9b34398b2e4735343d8bfeb8a68e4560). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-18T11:54:30Z; live verification pending.

## Verified completion

At 2026-12-18T11:57:03Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:364a4343e81f7df259f276ab64a268a9499feb3b7f20f5ae68b59f9553c1184e, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-18T11:57:19Z three consecutive uncached checks confirmed the exact backend and storefront identities.
