# One-off release: Alert when the eBay daily call allowance is nearly used up

On 16 Dec the 5,000 daily Trading calls ran out and every eBay creation failed for hours unseen; the 15-minute watchdog now raises a To-do when under a tenth are left.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 9842c1c8f2d810d76baaf39e13e2e5d629539697 (archive SHA-256 75b384d567967aab41189269b66b412477ec4537f579e70ea83f0fc3086557a8); commits since the live backend:

- 9842c1c8 feat(ebay): alert when eBay's daily Trading call allowance is nearly used up

## Exact-source validation

Home VM validation passed from 2026-12-16T08:12:06Z to 2026-12-16T08:24:25Z (12 min) with check plan proof=true, browser=functional. Phases: install 50s, source 229s, proof-standard-a 396s, proof-standard-b 408s, backend-scripts 415s, proof-recovery 447s, local-stack 458s, proof-inventory 1s. Backend units: 5445 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T081126Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:6edafa1b21e493301ee7acdbb46f913efc956f1061e9fccaa66140ac7d59d504
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:59cae1600134e874e4f5eb56a4bd53e039d9e7867bb4553dd04f89286f7f8efb (3385d21437db2e939fb002589e5e207a8b765eff), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T08:26:27Z; live verification pending.

## Verified completion

At 2026-12-16T08:28:56Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6edafa1b21e493301ee7acdbb46f913efc956f1061e9fccaa66140ac7d59d504, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T08:29:16Z three consecutive uncached checks confirmed the exact backend and storefront identities.
