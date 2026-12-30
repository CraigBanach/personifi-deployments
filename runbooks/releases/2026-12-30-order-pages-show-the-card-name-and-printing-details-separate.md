# One-off release: Order pages show the card name and printing details separately

On customers' order pages the card name and its printing details (set, number, finish, condition) are now separate lines instead of one long title. Storefront only, no migration.

Owner approval: "Owner, 29 Dec 2026: asked 'Can finished work go live overnight without asking you?' (anything finished that passes validation, including changes customers will see), answered 'Yes'". Exact main source 2bc1831371ec15577be01be60179d247f9d3fbac (archive SHA-256 5cf175501d9ce3402dbba505235235a383ceb7b1ad66c86b5d8754310ca4d918); commits since the live backend:

- 2bc18313 feat(storefront): show card name and printing details separately on orders

## Exact-source validation

Home VM validation passed from 2026-12-30T00:19:44Z to 2026-12-30T00:31:53Z (12 min) with check plan proof=false, browser=full. Phases: install 53s, source 251s, backend-scripts 295s, local-stack 423s. Backend units: 5819 passed, 0 failed. Browser results: stateful 39, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Not required by the change plan

Not run, by the change plan: multichannel stock proof (no backend runtime change). Evidence: /srv/freesplash-ci/admin/benchmark-20261230T001901Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c33f25b62b2531a466830d806098bc875e8a59b2b166495b2e4e4d3cfbf520a2 (unchanged)
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:72e8c66451cc1c8f252ee3deb13ce7653bc319ff29ca130b81797e1dfb075dfe

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c33f25b62b2531a466830d806098bc875e8a59b2b166495b2e4e4d3cfbf520a2 (4437fb952dc0dec9c6984deabc55e00e5ecf977a), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:6b7a204e0bf5bf46999525a4df4ecdc79e339e2871b0c61610ebb5b88dd48812 (4437fb952dc0dec9c6984deabc55e00e5ecf977a). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-30T00:33:36Z; live verification pending.

## Verified completion

At 2026-12-30T00:35:12Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c33f25b62b2531a466830d806098bc875e8a59b2b166495b2e4e4d3cfbf520a2, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:72e8c66451cc1c8f252ee3deb13ce7653bc319ff29ca130b81797e1dfb075dfe; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-30T00:35:54Z three consecutive uncached checks confirmed the exact backend and storefront identities.
