# One-off release: Cardmarket alerts: no email for bot checks or slow queue

Owner 17 Dec: email only urgent

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 06132dbc495a3c5013545404ccd71d252394d57a (archive SHA-256 2726d49f9d3a79df002875c2c3071252db6bba815d884881fc7012c82e1b4787); commits since the live backend:

- 06132dbc Cardmarket alerts: no email for a bot check or a slow job queue

## Exact-source validation

Home VM validation passed from 2026-12-18T12:42:43Z to 2026-12-18T12:57:16Z (15 min) with check plan proof=true, browser=functional. Phases: install 54s, source 276s, proof-standard-a 450s, backend-scripts 465s, proof-standard-b 479s, proof-recovery 515s, local-stack 542s, proof-inventory 0s. Backend units: 5699 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261218T124158Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:7a00ca46a0ea18d7993253503fc205b0fb3578a1c290531e7b0f5aa70b853182
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:67d67523e844bf67afd142099b2e76460e5aa35a392d3adf2c197dd56042dedc (5d2c929eff36a2bd1ac62595ade224226239cb60), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (4bd323fa9b34398b2e4735343d8bfeb8a68e4560). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-18T12:59:02Z; live verification pending.

## Verified completion

At 2026-12-18T13:01:16Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7a00ca46a0ea18d7993253503fc205b0fb3578a1c290531e7b0f5aa70b853182, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-18T13:01:50Z three consecutive uncached checks confirmed the exact backend and storefront identities.
