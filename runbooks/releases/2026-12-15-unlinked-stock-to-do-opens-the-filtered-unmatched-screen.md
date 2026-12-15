# One-off release: Unlinked-stock To-do opens the filtered Unmatched screen

The unlinked-stock To-do link opens Channels eBay Unmatched listings with the Selling shop stock filter already ticked.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source b4041e2b1b6052cea992c1ab725f7cb0ec47f26d (archive SHA-256 d655079bc3fe02ec9c5bfb6e2799956046f5c9e6705ee0b859b1812a4783e880); commits since the live backend:

- b4041e2b feat: unlinked-stock To-do opens Unmatched listings already filtered

## Exact-source validation

Home VM validation passed from 2026-12-15T15:58:40Z to 2026-12-15T16:10:46Z (12 min) with check plan proof=true, browser=functional. Phases: install 49s, source 221s, proof-standard-a 389s, backend-scripts 404s, proof-standard-b 407s, proof-recovery 441s, local-stack 454s, proof-inventory 0s. Backend units: 5409 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T155801Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:72cd74f5e4716895dd68e0cb1f4ffa25e937675954ab500f5ee63d2b28531dbb
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3199898727d16b242bd4576d86605c6f6bae34948741032e7205fd9e86a0d747 (3068fb13cb117c36354985f6de9e90540761b901), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T16:12:38Z; live verification pending.

## Verified completion

At 2026-12-15T16:14:26Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:72cd74f5e4716895dd68e0cb1f4ffa25e937675954ab500f5ee63d2b28531dbb, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T16:14:57Z three consecutive uncached checks confirmed the exact backend and storefront identities.
