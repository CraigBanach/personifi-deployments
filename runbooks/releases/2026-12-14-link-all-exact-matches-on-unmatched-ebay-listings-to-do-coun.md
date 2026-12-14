# One-off release: Link all exact matches on Unmatched eBay listings; To-do counts them

One button links unmatched eBay listings whose titles spell a shop SKU; the renewing To-do says how many (4 of 28 this week).

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source d3761558bc57ac492d7717f8ba82b1bd8e1bebd5 (archive SHA-256 e8226c406e6a341cb3c9ea95b88b00b126bfb8f31a1b34d38b585c683e36298e); commits since the live backend:

- d3761558 feat: renewing unmatched eBay To-do counts exact shop matches
- 5173dce3 feat: Link all exact matches on Unmatched eBay listings

## Exact-source validation

Home VM validation passed from 2026-12-14T19:21:34Z to 2026-12-14T19:33:51Z (12 min) with check plan proof=true, browser=functional. Phases: install 51s, source 224s, proof-standard-a 395s, backend-scripts 416s, proof-standard-b 416s, proof-recovery 449s, local-stack 459s, proof-inventory 0s. Backend units: 5369 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T192053Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:70da765b93e01e845ad56988d4a1e3891b344727d7420c5184b7a3122b86610e
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6d8547d159cf2aff9093fae0d483d6cc57601e5afe9b55f088bde4559b49494a (e562449c57c0105aaa8f7bae9124f194bde57c19), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T19:35:56Z; live verification pending.

## Verified completion

At 2026-12-14T19:37:40Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:70da765b93e01e845ad56988d4a1e3891b344727d7420c5184b7a3122b86610e, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T19:38:14Z three consecutive uncached checks confirmed the exact backend and storefront identities.
