# One-off release: CardTrader orders switch waits for Zero batch

GitHub Actions is billing-blocked. a454a54c makes the CardTrader orders switch refuse while old-flow Zero sales from the last 14 days are not yet in a weekly batch, so the switch cannot strand them.

Owner approval: "I approve the home-server route". Exact main source a454a54c3893d4e7371c64d21ce7762108f7c40d (archive SHA-256 0c9cf45739a8ef009f74d2ead7518f45a4b23e4e2d7ce2b664116bb237a25827); commits since the live backend:

- a454a54c fix: CardTrader orders switch waits until the old flow's Zero sales are batched

## Exact-source validation

Home VM validation passed from 2026-12-08T22:35:29Z to 2026-12-08T23:02:38Z (27 min) with check plan proof=true, browser=functional. Phases: install 68s, source 412s, local-stack 526s, backend-scripts 288s, proof-standard-a 279s, proof-standard-b 267s, proof-recovery 311s, proof-inventory 0s. Backend units: 5289 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261208T223444Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:4c5cb4d936f8989aaeb02f12047bcc008465c2092ca6a7758c5eed222fa05154
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:581dd960cedf8e96bbeaa4329b70d8a915a594929eb69365fa792dd1fd2d35bf (0c9134d9bce0d65eabb5bd853e9b8a3a7ce385f9), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-08T23:04:41Z; live verification pending.

## Verified completion

At 2026-12-08T23:08:02Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:4c5cb4d936f8989aaeb02f12047bcc008465c2092ca6a7758c5eed222fa05154, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-08T23:08:34Z three consecutive uncached checks confirmed the exact backend and storefront identities.
