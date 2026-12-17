# One-off release: Queue backlogs in ops health; account editor browser test reopens a swallowed click

Ops health reports Medusa queue backlogs (19 Nov 16h event lag); fixes the billing-address browser flake that blocked 297d7dab.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 702f3e2002a087c059dc17e24cc5ff25a79c988e (archive SHA-256 926aa36f4fed48a46a3a6e06f3521ed6e20e206531efc5f63c68c396d8ba5125); commits since the live backend:

- 702f3e20 docs: full suites on the rebased phase 6 branches
- e221d281 feat(ops-health): report event and workflow queue backlogs
- 82956422 test(storefront): reopen an account editor whose Edit click a refresh swallowed

## Exact-source validation

Home VM validation passed from 2026-12-17T00:32:13Z to 2026-12-17T00:48:28Z (16 min) with check plan proof=true, browser=full. Phases: install 54s, source 269s, backend-scripts 481s, proof-standard-a 490s, proof-standard-b 518s, proof-recovery 540s, local-stack 650s, proof-inventory 0s. Backend units: 5733 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261217T003133Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:15d7b900e8d8a202e7b5e08548e6ea2469beb39219917476ea1081fb951a27bf
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6ed151638ebe52f2d729c176c70f1c242506391f512ada6d585aa7b42549a451 (f85bf7bbe57907d1e493d5fe7fdecabdbab6ca1f), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T00:50:31Z; live verification pending.

## Verified completion

At 2026-12-17T00:53:12Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:15d7b900e8d8a202e7b5e08548e6ea2469beb39219917476ea1081fb951a27bf, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T00:53:52Z three consecutive uncached checks confirmed the exact backend and storefront identities.
