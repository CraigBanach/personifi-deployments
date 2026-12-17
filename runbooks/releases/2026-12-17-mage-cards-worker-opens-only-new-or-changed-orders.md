# One-off release: Mage Cards: worker opens only new or changed orders

Mage Cards session follow-up to the 17 Dec order-read fix

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source dab1a4ebfd445cdc64fae58e1f2920537e4a99ce (archive SHA-256 bc47745e058255f58d435831b500c4b3a5a23b22a24731c102727a64e6e5d63f); commits since the live backend:

- dab1a4eb Mage Cards: tell the worker each sale's status, so it opens only new or changed orders
- a6058f7a scripts: drop the separate over-showing SQL copy

## Exact-source validation

Home VM validation passed from 2026-12-17T19:30:10Z to 2026-12-17T19:42:51Z (13 min) with check plan proof=true, browser=functional. Phases: install 55s, source 242s, proof-standard-a 385s, backend-scripts 405s, proof-standard-b 413s, proof-recovery 447s, local-stack 463s, proof-inventory 0s. Backend units: 5743 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T192930Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:ed99968ce058e119803025c34431ce3709056c63a5d364ad65216ada9846bab1
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7bd04cf6c3bbc7cfe7a11c71ca78d08a83a91123e8245ab9082502fa31d4a4da (17cdb948b59d8bdcd122a1f64078a4c8ad7f994a), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35 (f28b14482fa579d6207f0d3f8489792e833dca11). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T19:44:57Z; live verification pending.

## Verified completion

At 2026-12-17T19:46:43Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ed99968ce058e119803025c34431ce3709056c63a5d364ad65216ada9846bab1, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T19:47:17Z three consecutive uncached checks confirmed the exact backend and storefront identities.
