# One-off release: Website pre-orders with a release date and a limit

Owner asked for pre-orders to go out (17 Dec)

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 4bd323fa9b34398b2e4735343d8bfeb8a68e4560 (archive SHA-256 fb81a7243ce661947c25a802f82f182c6b76255b4bd1dd0aa870915397452c15); commits since the live backend:

- 4bd323fa test: cover pre-orders in the storefront card, catalogue and basket checks
- ca638ba6 feat: take pre-orders on the website, with a release date and a limit

## Exact-source validation

Home VM validation passed from 2026-12-17T21:33:15Z to 2026-12-17T21:47:25Z (14 min) with check plan proof=true, browser=full. Phases: install 51s, source 240s, proof-standard-a 403s, backend-scripts 410s, proof-standard-b 436s, proof-recovery 464s, local-stack 558s, proof-inventory 0s. Backend units: 5775 passed, 0 failed. Browser results: stateful 39, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261217T213235Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:cad798bd189af677dbde29dd7ef9ce7a8170d483aa4acc99abe4c09b6b8367f5
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6b14160c767c4fb48c6dcd41e17af5782cf530c9c4d328c3197300a3bcf9ab06 (927b52dccdca9cd1c8d7d90387fc27e9a401f880), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35 (f28b14482fa579d6207f0d3f8489792e833dca11). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T21:50:24Z; live verification pending.

## Verified completion

At 2026-12-17T21:52:26Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:cad798bd189af677dbde29dd7ef9ce7a8170d483aa4acc99abe4c09b6b8367f5, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T21:52:42Z three consecutive uncached checks confirmed the exact backend and storefront identities.
