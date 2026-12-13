# One-off release: Ops health new-core order checks; old Cardmarket sent-but-open To-do removed

Ops health now reports orders taken by the new core per marketplace and the reserved, shipped and sent-back checks on each first new-core order (the gates for old-code removal). The old Cardmarket sent-but-open To-do check is removed: the last old-code Cardmarket order (#256) settled on 13 Dec and the old intake is gone. Full unit suite and typecheck green on the home server.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source e88e9d776a36ff34f85dc11c3d8af5a6017588a5 (archive SHA-256 8e7133524c70a5ff3fd2552cc2c7d27d6de10d9e2985f9e20b074ccdd39fbf9c); commits since the live backend:

- e88e9d77 refactor: remove the old Cardmarket 'sent but open' To-do check (phase 6)
- 6f9e868e feat: ops health shows the checks on each marketplace's first new-core order
- 571dd098 feat: ops health counts the orders the new core has taken per marketplace

## Exact-source validation

Home VM validation passed from 2026-12-13T21:21:50Z to 2026-12-13T21:34:11Z (12 min) with check plan proof=true, browser=functional. Phases: install 53s, source 228s, proof-standard-a 393s, proof-standard-b 407s, backend-scripts 420s, proof-recovery 444s, local-stack 457s, proof-inventory 0s. Backend units: 5392 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261213T212110Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:8f5d6ef9779a94560d870a8fbbe4f01f3ec779eb5a71a11ab7e5f4f5453adde6
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3fdef9cc051f259bf6975803ee0e9536d81165b7b7787023a9b4c6724978f6df (d5aef57359e5c9ba483e9f80900b2810f2a8a9ba), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-13T21:36:16Z; live verification pending.

## Verified completion

At 2026-12-13T21:38:29Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:8f5d6ef9779a94560d870a8fbbe4f01f3ec779eb5a71a11ab7e5f4f5453adde6, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-13T21:39:04Z three consecutive uncached checks confirmed the exact backend and storefront identities.
