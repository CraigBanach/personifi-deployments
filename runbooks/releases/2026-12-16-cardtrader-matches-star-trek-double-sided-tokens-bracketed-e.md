# One-off release: CardTrader matches Star Trek double-sided tokens, bracketed energies and Elite Four cards

Intake double-sided tokens were read as single tokens (8 Star Trek), and Volt L Energy plus 2 Elite Four cards were skipped on name spelling.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source c404bfb0738ed3c9e950a3b63510352a6a75f50c (archive SHA-256 f55ab69da12f67cdee59e70f8333dbb4492fb93ed2172eb9dedad779de4a037b); commits since the live backend:

- c404bfb0 fix(cardtrader): read 'Volt [L] Energy' and Elite Four names ('Rhyperior 4 Lv.55')
- e2376b96 fix(cardtrader): read double-sided intake tokens (t19-0-21-…-double-sided-token)

## Exact-source validation

Home VM validation passed from 2026-12-16T12:50:42Z to 2026-12-16T13:03:42Z (13 min) with check plan proof=true, browser=functional. Phases: install 83s, source 230s, proof-standard-a 393s, proof-standard-b 411s, backend-scripts 420s, proof-recovery 448s, local-stack 465s, proof-inventory 0s. Backend units: 5459 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T125002Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:cdf183f58de297438de9d009fc4890915bcdc14059877ac5efdd7adb69094329
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:74ab1846887b74f6f2b33a912038908686dbc3ee24cc0f461d9311cee482899c (38d429d997bfb162a85ffa0a6a8d5e597143f960), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T13:05:46Z; live verification pending.

## Verified completion

At 2026-12-16T13:09:12Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:cdf183f58de297438de9d009fc4890915bcdc14059877ac5efdd7adb69094329, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T13:09:40Z three consecutive uncached checks confirmed the exact backend and storefront identities.
