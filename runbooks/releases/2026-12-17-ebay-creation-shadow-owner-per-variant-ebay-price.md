# One-off release: eBay creation shadow: owner per-variant eBay price

Shadow rebuilds with ebay_price_override like the lifecycle

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 0d0e1ec42f42f48868ca1f8d1880a84872d5f55d (archive SHA-256 fb5d6b761db4b82a8edca4e73c6aac7789c83fbb1e2e7dfd2f145af777c25478); commits since the live backend:

- 0d0e1ec4 eBay creation shadow: rebuild with the owner's per-variant eBay price

## Exact-source validation

Home VM validation passed from 2026-12-17T09:09:48Z to 2026-12-17T09:24:04Z (14 min) with check plan proof=true, browser=functional. Phases: install 51s, source 270s, proof-standard-a 440s, backend-scripts 452s, proof-standard-b 478s, proof-recovery 510s, local-stack 534s, proof-inventory 0s. Backend units: 5730 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T090906Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c5df739d401a4a8b5618df779f6f950e8deaaa52cd6434bb516886815b5dc5df
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:38e59cf4b9eafabc4360ad80549e3fce3c27b650cc82c29a6f1c203c30f54c13 (037b81b4754072fff589279a13db69e62811a8c5), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T09:26:00Z; live verification pending.

## Verified completion

At 2026-12-17T09:27:31Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c5df739d401a4a8b5618df779f6f950e8deaaa52cd6434bb516886815b5dc5df, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T09:27:47Z three consecutive uncached checks confirmed the exact backend and storefront identities.
