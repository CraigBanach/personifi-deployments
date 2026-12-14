# One-off release: eBay listing alarms: plain words, no false nothing-listed

No urgent eBay listed nothing new today alarm when the day slot plan chose no new listings (14 Dec false alarm every 15 min); eBay watchdog notifications use To-do wording; two date-dependent tests fixed; home-check PostgreSQL option.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 6276762670bbb7ec1d80b57b1e5df9d2a7d8c717 (archive SHA-256 914fabe0f5594ca0952fc55f9a6ed438e4860211b2ec3313215cceff0d706ecf); commits since the live backend:

- 62767626 test: Cardmarket repeat-failure To-do test uses a fixed listing date
- d7fd47fc fix: no 'eBay listed nothing new today' alarm when the day's plan chose no new listings
- 7efbb3e5 test: Cardmarket recovery fixture uses one clock for its evidence rows
- e6ba872c fix: home-check's PostgreSQL wait loop runs on the home server
- 1ffb05bc fix: eBay daily-listing alerts say the problem and the fix in plain words
- 49d46dc6 chore: home-check can run the PostgreSQL proofs (HOME_CHECK_PG=1)

## Exact-source validation

Home VM validation passed from 2026-12-14T09:06:58Z to 2026-12-14T09:19:00Z (12 min) with check plan proof=true, browser=functional. Phases: install 49s, source 219s, proof-standard-a 388s, backend-scripts 400s, proof-standard-b 401s, proof-recovery 442s, local-stack 453s, proof-inventory 0s. Backend units: 5341 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T090619Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:f0251299e2597aa3e9c27dc33dd9f0da8ddcf0a6e7804da891a0f11530ea745c
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fb47a098cf5387630ffebeee63da6388b84b6abc5e18c02b07f70be3be2cf4fa (22ae8f684bbce7dd8dbc242588626731a67945c2), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T09:21:00Z; live verification pending.

## Verified completion

At 2026-12-14T09:24:03Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f0251299e2597aa3e9c27dc33dd9f0da8ddcf0a6e7804da891a0f11530ea745c, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T09:24:19Z three consecutive uncached checks confirmed the exact backend and storefront identities.
