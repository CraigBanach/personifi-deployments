# One-off release: Mage Cards: urgent To-do when order reads keep failing

Mage order reads failing since 18:34 froze Mage stock with no alert

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 17cdb948b59d8bdcd122a1f64078a4c8ad7f994a (archive SHA-256 936f20088b2f67eba536f451f321cd917453b3b362c6881e740aacb7da3a9156); commits since the live backend:

- 17cdb948 Mage Cards: urgent To-do as soon as order reads keep failing

## Exact-source validation

Home VM validation passed from 2026-12-17T19:11:58Z to 2026-12-17T19:24:50Z (13 min) with check plan proof=true, browser=functional. Phases: install 56s, source 246s, proof-standard-a 394s, proof-standard-b 412s, backend-scripts 420s, proof-recovery 455s, local-stack 469s, proof-inventory 0s. Backend units: 5743 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T191118Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:7bd04cf6c3bbc7cfe7a11c71ca78d08a83a91123e8245ab9082502fa31d4a4da
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fed8fc59beb27a0c69ecd3b08dda3bcd1f84e22bf748657eb03a41d2d9e4118a (cd460f90a2214cc16efa44196a6574206f53ae1b), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35 (f28b14482fa579d6207f0d3f8489792e833dca11). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T19:26:56Z; live verification pending.

## Verified completion

At 2026-12-17T19:28:49Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7bd04cf6c3bbc7cfe7a11c71ca78d08a83a91123e8245ab9082502fa31d4a4da, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T19:29:14Z three consecutive uncached checks confirmed the exact backend and storefront identities.
