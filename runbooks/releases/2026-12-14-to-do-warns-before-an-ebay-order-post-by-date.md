# One-off release: To-do warns before an eBay order post-by date

eBay late dispatch counts against the shop; the only unposted warning was after 14 days. Keeps eBay shipByDate on orders and raises an urgent To-do 12 hours before it.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 540e19dbe04e700f9b9fb38c2bf2be8f475b2bfc (archive SHA-256 228144d24e73151916c531d9dc5585375cd41ce2fb667ccb0c5521e33f888c06); commits since the live backend:

- 540e19db feat: To-do warns before an eBay order's post-by date

## Exact-source validation

Home VM validation passed from 2026-12-14T12:48:41Z to 2026-12-14T13:00:52Z (12 min) with check plan proof=true, browser=functional. Phases: install 48s, source 223s, proof-standard-a 389s, backend-scripts 409s, proof-standard-b 412s, proof-recovery 447s, local-stack 459s, proof-inventory 0s. Backend units: 5351 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T124801Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:82b8647b83291ab26990f3df02651476882087f95932ec47a93c9196391375b8
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b778bfa60273c7463241834fb3a8f72e284525575f84c005f01be3b758a89567 (a77456bc6fdb85d4cdaa35b6701dd236665c2c29), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T13:02:56Z; live verification pending.

## Verified completion

At 2026-12-14T13:05:25Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:82b8647b83291ab26990f3df02651476882087f95932ec47a93c9196391375b8, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T13:05:44Z three consecutive uncached checks confirmed the exact backend and storefront identities.
