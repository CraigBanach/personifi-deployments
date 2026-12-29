# One-off release: One customs line per tariff code on EU orders

Click & Drop charges EU duty per customs line, so Cardmarket #434's 14 singles were quoted £58.44. Cards sharing a tariff code and origin now go as one line; Royal Mail's own form quoted £6.00 for the same contents on one line.

Owner approval: "Standing instruction, 13 Dec 2026: Never wait for my go". Exact main source bcc785fed6bd3d35f910488f0ae01cfec3fa9589 (archive SHA-256 11cc18117f11fcdf8e946d35d37771ee451266b98b94f98526945fdb29e7e711); commits since the live backend:

- bcc785fe fix(click-and-drop): one customs line per tariff code and origin on EU orders

## Exact-source validation

Home VM validation passed from 2026-12-29T20:45:06Z to 2026-12-29T20:58:08Z (13 min) with check plan proof=true, browser=functional. Phases: install 53s, source 253s, proof-standard-a 385s, proof-recovery 406s, proof-standard-b 417s, backend-scripts 422s, local-stack 474s, proof-inventory 0s. Backend units: 5770 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261229T204424Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:52d3eb0b8066bb931430a65d2d2068cdb31e7d0eafbd22664fe962a12986fea5
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:2ec0459fa42b879e2ed2969b9ef778b3e0b182985189ac2d789b689c8445bb93 (ff73d7ffdceb3a76169f3849b97e980b1c72c0b8), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (cc3ec72a0b652fd12c979038f6caa2df9e0a8c6e). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-29T21:02:31Z; live verification pending.

## Verified completion

At 2026-12-29T21:04:34Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:52d3eb0b8066bb931430a65d2d2068cdb31e7d0eafbd22664fe962a12986fea5, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-29T21:04:48Z three consecutive uncached checks confirmed the exact backend and storefront identities.
