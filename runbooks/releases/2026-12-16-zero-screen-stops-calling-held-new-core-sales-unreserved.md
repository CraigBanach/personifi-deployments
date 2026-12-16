# One-off release: Zero screen stops calling held new-core sales unreserved

44057286 showed as both held and unreserved on the CardTrader Zero screen.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source fa5246a8bad6019b6d4feee6885139efab9d0386 (archive SHA-256 e68deae2b49739f46d6b2b474f2c90bf9b020dfddfcbae70d1f07ec060c216d6); commits since the live backend:

- fa5246a8 fix(cardtrader): Zero screen no longer calls a new-core held sale unreserved

## Exact-source validation

Home VM validation passed from 2026-12-16T16:10:03Z to 2026-12-16T16:22:24Z (12 min) with check plan proof=true, browser=functional. Phases: install 50s, source 231s, proof-standard-a 395s, proof-standard-b 409s, backend-scripts 412s, proof-recovery 448s, local-stack 459s, proof-inventory 0s. Backend units: 5478 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T160922Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:f8f1f2ed517716c8624277ff88e1409dadc1621ffedf94292182663554d9f118
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:35da810bb3c709f2fef12cc0ac6875946fd46df8646486534290c8b612c1e420 (401ac4213e88d0325add2ba24f856dd9ebc2b766), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T16:24:25Z; live verification pending.

## Verified completion

At 2026-12-16T16:26:40Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f8f1f2ed517716c8624277ff88e1409dadc1621ffedf94292182663554d9f118, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T16:27:14Z three consecutive uncached checks confirmed the exact backend and storefront identities.
