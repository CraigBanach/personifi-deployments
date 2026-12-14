# One-off release: Cardmarket Matching pages; unreadable sent order is a review

Cardmarket Matching search, filters and pages (dc5a65a9) with its Validate fixes; unreadable sent Cardmarket order is a review; ops health in-flight note.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source e562449c57c0105aaa8f7bae9124f194bde57c19 (archive SHA-256 6bf227990248acda47faf83b0cf7d5e94c39e298502fa2c46dd10997bd140795); commits since the live backend:

- e562449c fix: Validate after Cardmarket Matching pages (dc5a65a9)
- 76a68ade docs: phase 6 inventory: current switch state and branch heads
- b269d7ad fix: an unreadable Cardmarket order already sent is a review, not urgent
- dc5a65a9 feat: Cardmarket Matching search, filters and pages; photos on unlisted
- 063e8b51 test: ops health in-flight Cardmarket over-showing
- 677e6126 feat: ops health marks Cardmarket over-showing whose update is already on its way

## Exact-source validation

Home VM validation passed from 2026-12-14T18:38:36Z to 2026-12-14T18:50:41Z (12 min) with check plan proof=true, browser=functional. Phases: install 50s, source 221s, proof-standard-a 394s, backend-scripts 409s, proof-standard-b 410s, proof-recovery 445s, local-stack 453s, proof-inventory 0s. Backend units: 5367 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T183756Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:6d8547d159cf2aff9093fae0d483d6cc57601e5afe9b55f088bde4559b49494a
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b9f6051f6d9a45f0b0ee329344fbf79ac536f13beaded85c9a22ac2fddc61257 (65cd0ccaaf8d99940a6252122363d05b0c7993bd), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T18:52:26Z; live verification pending.

## Verified completion

At 2026-12-14T18:54:04Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6d8547d159cf2aff9093fae0d483d6cc57601e5afe9b55f088bde4559b49494a, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T18:54:44Z three consecutive uncached checks confirmed the exact backend and storefront identities.
