# One-off release: Unmatched listings Selling shop stock filter

Unmatched listings gets a Selling shop stock filter; the To-do early warning counts the same rows with the screen suggestion rule (13 on prod instead of a looser 19).

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 3068fb13cb117c36354985f6de9e90540761b901 (archive SHA-256 e38856d594ea4acd1dc1c82d630edb3647a67d8f6a30d6a9adee6d249cbfab22); commits since the live backend:

- 3068fb13 feat: Unmatched listings "Selling shop stock" filter; To-do counts the same rows
- be804bf6 docs: phase 6 inventory: planner and shadows rebased on today's main

## Exact-source validation

Home VM validation passed from 2026-12-15T15:40:49Z to 2026-12-15T15:53:04Z (12 min) with check plan proof=true, browser=functional. Phases: install 46s, source 228s, proof-standard-a 387s, proof-standard-b 410s, backend-scripts 415s, proof-recovery 444s, local-stack 460s, proof-inventory 0s. Backend units: 5409 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T154009Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:3199898727d16b242bd4576d86605c6f6bae34948741032e7205fd9e86a0d747
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:8b060e1dcd2306d6a5f8018cd73a54cf71b405a3d8fc1f3e06d68a839174930a (a4bd0697e7503de86191905dd91f4462991aeeec), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T15:55:11Z; live verification pending.

## Verified completion

At 2026-12-15T15:57:00Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3199898727d16b242bd4576d86605c6f6bae34948741032e7205fd9e86a0d747, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T15:57:29Z three consecutive uncached checks confirmed the exact backend and storefront identities.
