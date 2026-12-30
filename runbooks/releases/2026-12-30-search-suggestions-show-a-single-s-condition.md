# One-off release: Search suggestions show a single's condition

A suggested card's price means little without its condition: a Lightly Played Pikachu looked the same as a Near Mint one until its page was opened. Storefront only, no extra query.

Owner approval: "Owner, 29-30 Dec 2026: asked 'Can finished work go live overnight without asking you?' (anything finished that passes validation, including changes customers will see), answered 'Yes'". Exact main source d5d9b7b52500e2437c3ed960721915a409a46196 (archive SHA-256 bface38d0707d092e40f8af560635760e3341de10a026f1fa7a6955a799ec39a); commits since the live backend:

- d5d9b7b5 feat(shop): show a single's condition in search suggestions

## Exact-source validation

Home VM validation passed from 2026-12-30T02:17:17Z to 2026-12-30T02:29:44Z (12 min) with check plan proof=false, browser=full. Phases: install 57s, source 252s, backend-scripts 305s, local-stack 438s. Backend units: 5847 passed, 0 failed. Browser results: stateful 41, readonly 112, quick-add-repeat 20, zero unexpected and zero flaky. Not required by the change plan

Not run, by the change plan: multichannel stock proof (no backend runtime change). Evidence: /srv/freesplash-ci/admin/benchmark-20261230T021635Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:9b514d7d943cc3900bb2ae688b783d995f6494a54bd7c97fe7a0a6bdad348671 (unchanged)
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:f99a826c07096e87e6a722bf9116ce8a15ba17096a5de572f3f14e6728684ae7

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9b514d7d943cc3900bb2ae688b783d995f6494a54bd7c97fe7a0a6bdad348671 (e7fa63db487ff6c2db95b679a0d5acfb0586163c), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:23904a6760914bc59b92811baa132d01f744237fcf3561f64cbe25b99d64c65d (e7fa63db487ff6c2db95b679a0d5acfb0586163c). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-30T02:31:12Z; live verification pending.

## Verified completion

At 2026-12-30T02:32:52Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9b514d7d943cc3900bb2ae688b783d995f6494a54bd7c97fe7a0a6bdad348671, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:f99a826c07096e87e6a722bf9116ce8a15ba17096a5de572f3f14e6728684ae7; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-30T02:33:30Z three consecutive uncached checks confirmed the exact backend and storefront identities.
