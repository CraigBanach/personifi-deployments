# One-off release: Unlinked eBay sale To-do names the listing to link

The unlinked eBay sale To-do names the eBay item number to link when the order line kept it; home-check release wait tightened.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source c4ec09c9e59cef25b144921de0ca2daadbd19778 (archive SHA-256 18f69ca78418a7424354bad005c4a9207430ecc85fbdd0c8f0e06cd01a765b0a); commits since the live backend:

- c4ec09c9 feat: unlinked eBay sale To-do names the eBay listing to link
- 6b0832dd chore: home-check's release wait matches only the node release process

## Exact-source validation

Home VM validation passed from 2026-12-15T14:33:34Z to 2026-12-15T14:45:45Z (12 min) with check plan proof=true, browser=functional. Phases: install 52s, source 223s, proof-standard-a 393s, proof-standard-b 409s, backend-scripts 411s, proof-recovery 445s, local-stack 454s, proof-inventory 0s. Backend units: 5407 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T143251Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:b3ff72248a13753092d4b88582f61d3df753211267daee4cf46afca89d6bce61
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:00d3271747c805c9df42c9e73a46f7c5ebc72c3f99a82701dc8548dda2e84c2b (3fe60ca058e5c39d02fbd8cb10448aefd47e7696), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T14:47:50Z; live verification pending.

## Verified completion

At 2026-12-15T14:50:48Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b3ff72248a13753092d4b88582f61d3df753211267daee4cf46afca89d6bce61, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T14:51:09Z three consecutive uncached checks confirmed the exact backend and storefront identities.
