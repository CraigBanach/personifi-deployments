# One-off release: Mage logo and names

The owner asked for the Mage logo; also adds its name to Today, Shop settings, the activity log and order pages.

Owner approval: "Add the Icon etc. to Mage (owner, 16 Dec); Never wait for my go (owner, 13 Dec)". Exact main source 3140a24d5e873acfdad14718d43c8e857272ce1a (archive SHA-256 ab04b541200636e2f4770507745be61f7967e767b995f9bf4c61a28f04f8143a); commits since the live backend:

- 3140a24d feat(mage): show Mage's logo and name wherever the other channels have theirs
- 10e17513 feat: collection offer job reads Excel card lists

## Exact-source validation

Home VM validation passed from 2026-12-16T17:44:20Z to 2026-12-16T18:01:16Z (17 min) with check plan proof=true, browser=functional. Phases: install 69s, source 463s, proof-standard-a 413s, backend-scripts 419s, proof-standard-b 425s, proof-recovery 462s, local-stack 483s, proof-inventory 0s. Backend units: 5492 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T174334Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:0f0ffb11d3c5dd6a48cf5b0e62f2328287164d792541fbfc409e1d405508c975
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:1d2c19acdced1ffa797bdeb9473e749acf6e5db2e5dff56bfd507f6a79ced05d (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:87fffd8d10df91305c244143df5f18bc157a4204f6201843fafb9f23f4926e04 (9a8875bda5eab7bb003686acdf538c42dcddc145), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:1d2c19acdced1ffa797bdeb9473e749acf6e5db2e5dff56bfd507f6a79ced05d (54c97ad3fd8f2a6bffec45bc5f64a46e9964516f). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T18:03:12Z; live verification pending.

## Verified completion

At 2026-12-16T18:05:41Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:0f0ffb11d3c5dd6a48cf5b0e62f2328287164d792541fbfc409e1d405508c975, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:1d2c19acdced1ffa797bdeb9473e749acf6e5db2e5dff56bfd507f6a79ced05d; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T18:06:01Z three consecutive uncached checks confirmed the exact backend and storefront identities.
