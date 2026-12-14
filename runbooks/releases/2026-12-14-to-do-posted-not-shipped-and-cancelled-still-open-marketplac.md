# One-off release: To-do: posted-not-shipped and cancelled-still-open marketplace orders

Safety nets after #355: urgent To-do items for marketplace orders posted there but not shipped in Medusa, and cancelled there but still open in Medusa; a failed Medusa cancel now sets a problem.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source ec24a2bb2d88f32bd256229f1811b1bf19925066 (archive SHA-256 5dd7c7080e496989992eaea8b3e189b11a552b6703ca8f695ddc4aeee4e85178); commits since the live backend:

- ec24a2bb test: To-do has 35 sources (posted-not-shipped, cancelled-still-open)
- 80c41a39 fix: a marketplace cancellation that fails to cancel in Medusa is flagged
- 145b7ad4 feat: To-do flags marketplace orders posted there but not shipped in Medusa

## Exact-source validation

Home VM validation passed from 2026-12-14T11:59:36Z to 2026-12-14T12:11:42Z (12 min) with check plan proof=true, browser=functional. Phases: install 51s, source 220s, proof-standard-a 396s, backend-scripts 407s, proof-standard-b 410s, proof-recovery 447s, local-stack 453s, proof-inventory 0s. Backend units: 5348 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T115856Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:7bad154b4e5167445dc409973b04cc0bbc52552bfdd445013d349fe54d99e92c
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c425221580e17ec894d033988d336e3efddb41c21e860fa1afe6b790cf072b22 (ad0a694b8ab7ea5adaf5966f7eae03498730e630), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T12:13:55Z; live verification pending.

## Verified completion

At 2026-12-14T12:16:19Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7bad154b4e5167445dc409973b04cc0bbc52552bfdd445013d349fe54d99e92c, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T12:16:43Z three consecutive uncached checks confirmed the exact backend and storefront identities.
