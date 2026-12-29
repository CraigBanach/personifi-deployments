# One-off release: Missing-address alert waits until the order is paid

Cardmarket order 432 raised an urgent missing-address alert before its buyer had paid. The hour now counts from payment.

Owner approval: "Yes (owner, 29 Dec 2026, asked whether to run Validate on f54931cc and release it to production if it passes)". Exact main source f54931cc442b57546b354fb9c7e22f0862bf9c17 (archive SHA-256 349f4c0bb6f0bd0fd702a51c35ab3ac44dfd4b10acccb716b96a0a27b8668228); commits since the live backend:

- f54931cc fix(alerts): ask for a missing delivery address only once the order is paid

## Exact-source validation

Home VM validation passed from 2026-12-29T22:18:10Z to 2026-12-29T22:31:14Z (13 min) with check plan proof=true, browser=functional. Phases: install 56s, source 250s, proof-standard-a 384s, proof-recovery 410s, backend-scripts 421s, proof-standard-b 422s, local-stack 477s, proof-inventory 0s. Backend units: 5771 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261229T221727Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:1a3153bb18d862adf32966d77415300ef0f1d9b83dbfab227198057091539b13
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:52d3eb0b8066bb931430a65d2d2068cdb31e7d0eafbd22664fe962a12986fea5 (bcc785fed6bd3d35f910488f0ae01cfec3fa9589), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (cc3ec72a0b652fd12c979038f6caa2df9e0a8c6e). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-29T22:33:05Z; live verification pending.

## Verified completion

At 2026-12-29T22:36:56Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1a3153bb18d862adf32966d77415300ef0f1d9b83dbfab227198057091539b13, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-29T22:37:24Z three consecutive uncached checks confirmed the exact backend and storefront identities.
