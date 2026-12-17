# One-off release: Cardmarket Find retry; Money → Prices eBay look-up fixes

Retry Cloudflare-blocked owner Finds; peer price-review fixes

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 5f37dda9d258883468cbd668f67ad619fa6c8ac1 (archive SHA-256 b4c37d0e0c97d4cff20e815fd494a6aca86669c2e8ed64efafe87a2ad9b1bfb7); commits since the live backend:

- 5f37dda9 test: Cardmarket product-find job mocks the Find retry
- 14e01749 fix(prices): remind to check the card number on eBay
- 3236e442 fix(prices): eBay look-up links search the words sellers write
- 03c80196 Cardmarket: retry an owner's Find that met Cloudflare's check
- 27ff7c18 docs: record the owner's eBay listing decisions (cannot_end final, creation stays)

## Exact-source validation

Home VM validation passed from 2026-12-17T22:17:41Z to 2026-12-17T22:31:28Z (14 min) with check plan proof=true, browser=functional. Phases: install 56s, source 287s, proof-standard-a 396s, backend-scripts 421s, proof-standard-b 421s, proof-recovery 460s, local-stack 482s, proof-inventory 0s. Backend units: 5780 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T221701Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:9942eb470e76140a42146864216b4464b87a65579cec4ba7d25190794fd25f8e
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:cad798bd189af677dbde29dd7ef9ce7a8170d483aa4acc99abe4c09b6b8367f5 (4bd323fa9b34398b2e4735343d8bfeb8a68e4560), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (4bd323fa9b34398b2e4735343d8bfeb8a68e4560). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T22:33:34Z; live verification pending.

## Verified completion

At 2026-12-17T22:36:04Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9942eb470e76140a42146864216b4464b87a65579cec4ba7d25190794fd25f8e, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T22:36:23Z three consecutive uncached checks confirmed the exact backend and storefront identities.
