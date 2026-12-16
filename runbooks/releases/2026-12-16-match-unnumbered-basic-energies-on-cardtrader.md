# One-off release: Match unnumbered basic energies on CardTrader

SortSwift numbers 2017 Unnumbered energies by year; CardTrader lists them with no number and the year as version, so 3 in-stock energies were skipped.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 38d429d997bfb162a85ffa0a6a8d5e597143f960 (archive SHA-256 16520ac3aac203bd7f978252d0fd9e2d5d2e61eb4011ea8cfe2a87161589bf94); commits since the live backend:

- 38d429d9 fix(cardtrader): match unnumbered basic energies by year

## Exact-source validation

Home VM validation passed from 2026-12-16T12:02:31Z to 2026-12-16T12:15:16Z (13 min) with check plan proof=true, browser=functional. Phases: install 80s, source 224s, proof-standard-a 385s, proof-standard-b 404s, backend-scripts 414s, proof-recovery 443s, local-stack 460s, proof-inventory 0s. Backend units: 5459 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T120150Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:74ab1846887b74f6f2b33a912038908686dbc3ee24cc0f461d9311cee482899c
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9d6b5e8162056c00f95e020acf541b43afe0e653f3479a192621c6ce83566b62 (b6719dc0ef9638cc04a9e2df6f347a149043b91d), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T12:17:30Z; live verification pending.

## Verified completion

At 2026-12-16T12:19:55Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:74ab1846887b74f6f2b33a912038908686dbc3ee24cc0f461d9311cee482899c, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T12:20:23Z three consecutive uncached checks confirmed the exact backend and storefront identities.
