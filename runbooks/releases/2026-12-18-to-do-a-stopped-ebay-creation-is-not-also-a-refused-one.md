# One-off release: To-do: a stopped eBay creation is not also a refused one

PKM-BS-74 showed twice with wrong Relist advice

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 5d3f8c775f90c2ae5c492cdaa4740d9c23903603 (archive SHA-256 311dfb7728007dd544787632d2f6fa40238685247606dbdc83dbc5d1efa0080e); commits since the live backend:

- 5d3f8c77 To-do: a stopped eBay creation is not also a refused one

## Exact-source validation

Home VM validation passed from 2026-12-18T14:19:47Z to 2026-12-18T14:34:29Z (15 min) with check plan proof=true, browser=functional. Phases: install 56s, source 274s, proof-standard-a 458s, backend-scripts 475s, proof-standard-b 489s, proof-recovery 530s, local-stack 551s, proof-inventory 0s. Backend units: 5704 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261218T141906Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:3977bd07ac7c314677402e3f28993fcec900645d58706fc8ef28209e24ffafa5
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c06bd4c108e8b251faba3a840106286140d1fb63cced332d42605f8ac7365dd0 (c8954b07992bd91eaea97910744cb8414bca9d67), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (4bd323fa9b34398b2e4735343d8bfeb8a68e4560). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-18T14:36:39Z; live verification pending.

## Verified completion

At 2026-12-18T14:38:32Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3977bd07ac7c314677402e3f28993fcec900645d58706fc8ef28209e24ffafa5, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-18T14:38:57Z three consecutive uncached checks confirmed the exact backend and storefront identities.
