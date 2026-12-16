# One-off release: To-do names a marketplace that lists plenty and never sells

CardNexus has 5341 cards listed and no order in 90 days; nothing flagged it.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 9a8875bda5eab7bb003686acdf538c42dcddc145 (archive SHA-256 1c347cc2232ec8c4ddf3ffb1248d48b9d00f48a340650f2a500349f2f5276b5d); commits since the live backend:

- 9a8875bd feat(todo): name a marketplace that lists plenty and never sells

## Exact-source validation

Home VM validation passed from 2026-12-16T17:25:04Z to 2026-12-16T17:38:30Z (13 min) with check plan proof=true, browser=functional. Phases: install 53s, source 277s, proof-standard-a 409s, backend-scripts 412s, proof-standard-b 425s, proof-recovery 463s, local-stack 474s, proof-inventory 0s. Backend units: 5492 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T172421Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:87fffd8d10df91305c244143df5f18bc157a4204f6201843fafb9f23f4926e04
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:1d2c19acdced1ffa797bdeb9473e749acf6e5db2e5dff56bfd507f6a79ced05d (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:429dc1f2bd0305daea6edb8c3c1b4573fad3a228f57ed4188f27d11b12c0a885 (54c97ad3fd8f2a6bffec45bc5f64a46e9964516f), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:1d2c19acdced1ffa797bdeb9473e749acf6e5db2e5dff56bfd507f6a79ced05d (54c97ad3fd8f2a6bffec45bc5f64a46e9964516f). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T17:39:07Z; live verification pending.

## Verified completion

At 2026-12-16T17:42:09Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:87fffd8d10df91305c244143df5f18bc157a4204f6201843fafb9f23f4926e04, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:1d2c19acdced1ffa797bdeb9473e749acf6e5db2e5dff56bfd507f6a79ced05d; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T17:42:27Z three consecutive uncached checks confirmed the exact backend and storefront identities.
