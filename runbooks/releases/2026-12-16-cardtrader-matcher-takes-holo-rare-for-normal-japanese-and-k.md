# One-off release: CardTrader matcher takes Holo Rare for normal Japanese and Korean rares

Japanese and Korean sets print rares only as holo; 13 in-stock cards marked normal were skipped as printing mismatch.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source d20ff6f5224f0fad1d6f773f5cbed601f1178ded (archive SHA-256 d1ba0bf45245e8a281d4878840241b41e822e33f988c2bb7c653ce5d3e637617); commits since the live backend:

- d20ff6f5 fix: CardTrader matcher takes the Holo Rare printing for 'normal' Japanese and Korean rares

## Exact-source validation

Home VM validation passed from 2026-12-16T03:37:20Z to 2026-12-16T03:49:48Z (12 min) with check plan proof=true, browser=functional. Phases: install 50s, source 230s, proof-standard-a 403s, proof-standard-b 417s, backend-scripts 421s, proof-recovery 453s, local-stack 467s, proof-inventory 0s. Backend units: 5437 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T033641Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:5a0070b168b1303cefa69a7047722da7ab6443095e27a8200f18a39c359b7571
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1e469dbaaf924e2f3dfae946b1093072c9da3c678125c446e749a1a8020e942b (78120c423751bec046afe3a6c375718f4596dd99), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T03:51:37Z; live verification pending.

## Verified completion

At 2026-12-16T03:53:31Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:5a0070b168b1303cefa69a7047722da7ab6443095e27a8200f18a39c359b7571, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T03:53:54Z three consecutive uncached checks confirmed the exact backend and storefront identities.
