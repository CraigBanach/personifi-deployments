# One-off release: eBay creations follow the new core plan even with ends off

Switching ends off would have handed creations back to the old shortlist

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source cf8a2611aa94065d842ff61847f3b7cb38004a62 (archive SHA-256 8503ff4e27e73115ab5b034652be2dfc7fb0a44165d0b86b47c8eefcc335afbf); commits since the live backend:

- cf8a2611 eBay creations follow the new core's plan even with ends off
- d289fc9d docs: eBay creation executor already exists; step 3 is not a rewrite
- 78e809aa docs: eBay creation shadow matched 17/17; executor reuses the listing journal

## Exact-source validation

Home VM validation passed from 2026-12-17T09:38:19Z to 2026-12-17T09:52:59Z (15 min) with check plan proof=true, browser=functional. Phases: install 66s, source 274s, proof-standard-a 455s, backend-scripts 463s, proof-standard-b 485s, proof-recovery 525s, local-stack 539s, proof-inventory 0s. Backend units: 5732 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T093740Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:e158c28e0e1d5f4936a64c523cab4ea655179fd6431156e1502970895519bbd7
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c5df739d401a4a8b5618df779f6f950e8deaaa52cd6434bb516886815b5dc5df (0d0e1ec42f42f48868ca1f8d1880a84872d5f55d), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T09:56:04Z; live verification pending.

## Verified completion

At 2026-12-17T09:58:05Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e158c28e0e1d5f4936a64c523cab4ea655179fd6431156e1502970895519bbd7, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T09:58:22Z three consecutive uncached checks confirmed the exact backend and storefront identities.
