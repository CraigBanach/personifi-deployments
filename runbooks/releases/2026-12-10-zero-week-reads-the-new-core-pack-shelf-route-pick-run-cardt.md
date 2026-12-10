# One-off release: Zero week reads the new core; Pack shelf route; pick-run CardTrader hint; remove Packed shared orders page

CardTrader orders switch readiness; phase 5 Pack; phase 6 removal of an unused page

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 8c3d75c0288e63c9e2135ec3f643f8983e6e23bf (archive SHA-256 22444650720c3003a389b996492f61f8522425213152337a18eaeec28e0bfbde); commits since the live backend:

- 8c3d75c0 chore: remove the Packed shared orders admin page
- 1479de28 feat: Pack shows the shelf route across all orders
- 06c2ae74 feat: pick run tells how to handle a missing card on a new-core CardTrader order
- bb547adf feat: Zero week panel reads the new core's held sales and batches
- 5a2b3c99 docs: phase 6 inventory lists test-only files and the eBay orders switch review

## Exact-source validation

Home VM validation passed from 2026-12-10T05:39:42Z to 2026-12-10T06:06:36Z (27 min) with check plan proof=true, browser=functional. Phases: install 49s, source 407s, local-stack 519s, backend-scripts 296s, proof-standard-a 280s, proof-standard-b 267s, proof-recovery 310s, proof-inventory 0s. Backend units: 5322 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261210T053902Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:f570792a19694a69b6b6b711d653c7a19cb42be6f214a64cd0afd6c72c203216
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:706582f6bf3ad3b9ad672042e4e3eeabadd0412fb03f6e1dd7b6c8aec96b0852 (ce99105a7ea3baa206f29ee2aad1cbc08a5f98ed), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-10T06:11:54Z; live verification pending.

## Verified completion

At 2026-12-10T06:13:28Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f570792a19694a69b6b6b711d653c7a19cb42be6f214a64cd0afd6c72c203216, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-10T06:13:43Z three consecutive uncached checks confirmed the exact backend and storefront identities.
