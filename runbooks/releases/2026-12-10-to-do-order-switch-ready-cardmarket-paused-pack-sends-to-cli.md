# One-off release: To-do: order switch ready, Cardmarket paused; Pack sends to Click & Drop and shows bins; Cardmarket product-page back-off

Switch readiness; phase 5 Pack; Cardmarket list_products failing every 10 min on Cloudflare (re-run after a homepage rotation flake)

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source ce99105a7ea3baa206f29ee2aad1cbc08a5f98ed (archive SHA-256 c7eb5c93dc6db09088f4b386f70653552b7fff95e707d55a8e70dd71bdb8cfcb); commits since the live backend:

- ce99105a feat: Pack shows the bin for each card still to pick
- 51bc6dc5 feat: To-do says when Cardmarket product-page listing is paused
- 0e2c7456 fix: scheduled Cardmarket product-page listing backs off after Cloudflare challenges
- 656c61bb feat: Cardmarket unconfirmed-listings To-do says when they are still arriving
- 3ee62107 feat: Pack sends a fulfilled order to Click & Drop itself
- 22b06b5a feat: To-do says when an order switch is ready to turn on

## Exact-source validation

Home VM validation passed from 2026-12-10T05:01:15Z to 2026-12-10T05:28:10Z (27 min) with check plan proof=true, browser=functional. Phases: install 52s, source 413s, local-stack 518s, backend-scripts 287s, proof-standard-a 278s, proof-standard-b 270s, proof-recovery 313s, proof-inventory 0s. Backend units: 5326 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261210T050035Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:706582f6bf3ad3b9ad672042e4e3eeabadd0412fb03f6e1dd7b6c8aec96b0852
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6152d02f5f546f7a92999d2f43a83c1df7e96af7bdf40ce3243b64f667f679b9 (e24b8cc250bcad113d8d07b069e6d50957c46718), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-10T05:33:29Z; live verification pending.

## Verified completion

At 2026-12-10T05:37:16Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:706582f6bf3ad3b9ad672042e4e3eeabadd0412fb03f6e1dd7b6c8aec96b0852, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-10T05:37:51Z three consecutive uncached checks confirmed the exact backend and storefront identities.
