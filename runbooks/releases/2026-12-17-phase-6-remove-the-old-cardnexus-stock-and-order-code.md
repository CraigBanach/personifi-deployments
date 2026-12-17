# One-off release: Phase 6: remove the old CardNexus stock and order code

Owner decided 17 Dec: remove now; new core has run CardNexus since early Dec; checks green

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source aebf242804ef8fe6e569895cdb04283f18d91e7f (archive SHA-256 eefe0ac65c10325601f685f70c186287d4a56a167db1bd911ce9dab1551aac7c); commits since the live backend:

- aebf2428 Merge remote-tracking branch 'origin/main' into phase6-cardnexus
- d76a9c2e Merge remote-tracking branch 'origin/main' into phase6-cardnexus
- ec0779cd refactor: drop To-do's old CardNexus order intake check
- e83c8a82 refactor: remove the old CardNexus order flow and stock sync (redesign phase 6)

## Exact-source validation

Home VM validation passed from 2026-12-17T22:37:33Z to 2026-12-17T22:53:47Z (16 min) with check plan proof=true, browser=functional. Phases: install 56s, source 324s, proof-standard-a 498s, backend-scripts 516s, proof-standard-b 538s, proof-recovery 567s, local-stack 593s, proof-inventory 0s. Backend units: 5723 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T223653Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:dff6e0596ec3ddc8d0c8f5ed6b758c1b45f2f1c0cf5fd4836064317dbd6da07e
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9942eb470e76140a42146864216b4464b87a65579cec4ba7d25190794fd25f8e (5f37dda9d258883468cbd668f67ad619fa6c8ac1), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (4bd323fa9b34398b2e4735343d8bfeb8a68e4560). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T22:55:57Z; live verification pending.

## Verified completion

At 2026-12-17T22:57:42Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:dff6e0596ec3ddc8d0c8f5ed6b758c1b45f2f1c0cf5fd4836064317dbd6da07e, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T22:58:16Z three consecutive uncached checks confirmed the exact backend and storefront identities.
