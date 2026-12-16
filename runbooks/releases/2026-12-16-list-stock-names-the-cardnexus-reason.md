# One-off release: List stock names the CardNexus reason

The CardNexus Why line showed 317 bare not matched. It now names the mapping review reason or whether a CardTrader match exists to start from.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 1af2d2c26aa50b38e6e194d7499b3fbf75f6cbf5 (archive SHA-256 2fa3afa8158f905db9958eee99ae913e776183ccafccb7cf60898774467d6e15); commits since the live backend:

- 1af2d2c2 feat: List stock names CardNexus's reason for each unmatched in-stock item

## Exact-source validation

Home VM validation passed from 2026-12-16T04:20:23Z to 2026-12-16T04:32:39Z (12 min) with check plan proof=true, browser=functional. Phases: install 50s, source 227s, proof-standard-a 394s, proof-standard-b 403s, backend-scripts 407s, proof-recovery 443s, local-stack 457s, proof-inventory 0s. Backend units: 5438 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T041944Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:0d380553cd150f9194d0057c83cf1600c57452bbb8841e6c73c6cdad3d64f63b
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:08d4e5fcca58e88188723d2d4c3bf2024f0046ac4c13b30e6c42d911bd64dc63 (0a085e43cdee993be46ea56b29ffa70680993c03), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T04:34:46Z; live verification pending.

## Verified completion

At 2026-12-16T04:37:05Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:0d380553cd150f9194d0057c83cf1600c57452bbb8841e6c73c6cdad3d64f63b, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T04:37:34Z three consecutive uncached checks confirmed the exact backend and storefront identities.
