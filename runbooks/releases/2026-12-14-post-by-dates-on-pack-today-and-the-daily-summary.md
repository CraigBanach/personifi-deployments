# One-off release: Post-by dates on Pack, Today and the daily summary

Shows eBay post-by dates on each Pack row and counts orders that must be posted today on Today and in the 07:05 summary.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 3d5c04d74da995716d513ab4955c647f5dd69c59 (archive SHA-256 9597df364eb4209eb95c345486376552d262bc16f2249dc12a36e8106c432064); commits since the live backend:

- 3d5c04d7 test: Today's pack summary includes post_today
- 618597be feat: Today and the daily summary say how many orders must be posted today
- c311f730 feat: Pack shows each order's post-by date

## Exact-source validation

Home VM validation passed from 2026-12-14T13:08:52Z to 2026-12-14T13:21:03Z (12 min) with check plan proof=true, browser=functional. Phases: install 51s, source 220s, proof-standard-a 393s, backend-scripts 406s, proof-standard-b 410s, proof-recovery 444s, local-stack 458s, proof-inventory 0s. Backend units: 5353 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T130813Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:3c85e71fc4fae4bef4eb991f3fe69236fbcaa4d40237adf3917d9ccda0c4aa9d
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:82b8647b83291ab26990f3df02651476882087f95932ec47a93c9196391375b8 (540e19dbe04e700f9b9fb38c2bf2be8f475b2bfc), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T13:23:14Z; live verification pending.

## Verified completion

At 2026-12-14T13:25:43Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3c85e71fc4fae4bef4eb991f3fe69236fbcaa4d40237adf3917d9ccda0c4aa9d, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T13:26:02Z three consecutive uncached checks confirmed the exact backend and storefront identities.
