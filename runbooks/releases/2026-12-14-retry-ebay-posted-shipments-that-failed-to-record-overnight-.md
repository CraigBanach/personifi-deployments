# One-off release: Retry eBay-posted shipments that failed to record; overnight reminders at 07:00

#355 was posted on eBay 13 Dec but its Medusa shipment failed part-way and was never retried or flagged. Failures now raise a To-do and retry on the next eBay read. Also: urgent reminders for problems still open wait until 07:00 instead of midnight.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source ad0a694b8ab7ea5adaf5966f7eae03498730e630 (archive SHA-256 17ee4afb11ddb3955c6d6a67b87fb85175d4273286f00f8302b1aa23e34a1c84); commits since the live backend:

- ad0a694b fix: an eBay-posted order whose shipment failed to record is flagged and retried
- c7a8e65e fix: urgent reminders for problems still open wait until 07:00

## Exact-source validation

Home VM validation passed from 2026-12-14T11:40:33Z to 2026-12-14T11:52:38Z (12 min) with check plan proof=true, browser=functional. Phases: install 52s, source 221s, proof-standard-a 386s, backend-scripts 401s, proof-standard-b 404s, proof-recovery 441s, local-stack 451s, proof-inventory 0s. Backend units: 5345 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T113954Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c425221580e17ec894d033988d336e3efddb41c21e860fa1afe6b790cf072b22
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:0bf2f3f3a78909b78393b19f73b5bfbc5554ec74bc1597349f9fbf115cbabea8 (a73e5bd24028413cda1ba0416b9cf71e8854cbe6), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T11:54:21Z; live verification pending.

## Verified completion

At 2026-12-14T11:55:58Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c425221580e17ec894d033988d336e3efddb41c21e860fa1afe6b790cf072b22, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T11:56:39Z three consecutive uncached checks confirmed the exact backend and storefront identities.
