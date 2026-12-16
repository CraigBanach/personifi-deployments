# One-off release: Match gallery cards on CardTrader

CardTrader keeps Galarian and Trainer Gallery cards in the main set numbered GG63 or TG02; ours carry gallery set codes and were skipped.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 4224febc9c99016281f4b8714c1f067b243fd2b0 (archive SHA-256 0a6d5140e158202fbc8edc808c1abcc268935bf876320eb30ba09f4d8bba9bcc); commits since the live backend:

- 4224febc fix(cardtrader): find gallery cards in the main set (crz-gg, sit-tg)

## Exact-source validation

Home VM validation passed from 2026-12-16T10:48:09Z to 2026-12-16T11:01:30Z (13 min) with check plan proof=true, browser=functional. Phases: install 87s, source 247s, proof-standard-a 392s, proof-standard-b 405s, backend-scripts 415s, proof-recovery 445s, local-stack 464s, proof-inventory 1s. Backend units: 5449 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T104728Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:ea3d4f24eea6fdddcca4d0e495232077259935e34ce8a9060bb8e41887fb5330
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9c2f78ae64138cb9f988eb4597b393d9cc45f56efa60f0a0625607274bad0d8f (4fe2a6a9516e2cec6c299540f8538a2153f637b7), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T11:03:40Z; live verification pending.

## Verified completion

At 2026-12-16T11:05:58Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ea3d4f24eea6fdddcca4d0e495232077259935e34ce8a9060bb8e41887fb5330, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T11:06:34Z three consecutive uncached checks confirmed the exact backend and storefront identities.
