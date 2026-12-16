# One-off release: eBay creation shares one seller export per run

A full GetMyeBaySelling export per product used the whole daily 5,000-call Trading allowance; every creation then failed as export incomplete (182 stuck), and Best Offer, relist and end calls were refused.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 3385d21437db2e939fb002589e5e207a8b765eff (archive SHA-256 f45f9f1c3222b5e2423c6cf48de41c647e3dfc44ec518ba8432a2797a549573d); commits since the live backend:

- 3385d214 fix: eBay creation shares one seller export per run instead of one per product

## Exact-source validation

Home VM validation passed from 2026-12-16T07:25:36Z to 2026-12-16T07:37:44Z (12 min) with check plan proof=true, browser=functional. Phases: install 47s, source 225s, proof-standard-a 394s, proof-standard-b 406s, backend-scripts 406s, proof-recovery 444s, local-stack 455s, proof-inventory 0s. Backend units: 5444 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T072457Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:59cae1600134e874e4f5eb56a4bd53e039d9e7867bb4553dd04f89286f7f8efb
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:2ac07dcffe89206c9b5daed9bd843ce863fa01d3f430b1eb8b577cf3387185e2 (b4edb02dcd237f93366f8502d68eb6b89432f168), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T07:39:56Z; live verification pending.

## Verified completion

At 2026-12-16T07:42:24Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:59cae1600134e874e4f5eb56a4bd53e039d9e7867bb4553dd04f89286f7f8efb, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T07:42:45Z three consecutive uncached checks confirmed the exact backend and storefront identities.
