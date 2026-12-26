# One-off release: Total item quantity on the admin order page

Medusa shows each line's quantity but never the order total. A small admin widget adds a Total items box at the top of the order page's right-hand column. Admin display only; no migrations or storefront change.

Owner approval: "yes, validate and release it". Exact main source cfdd2d7fad26664775208c5f71cd8a84b1e85c15 (archive SHA-256 71eb81f7999419d0d17a42e554e620839ba1a5806caa39154ee85b36397d54e8); commits since the live backend:

- cfdd2d7f feat(admin): show the total item quantity on the order page

## Exact-source validation

Home VM validation passed from 2026-12-26T11:11:19Z to 2026-12-26T11:21:17Z (10 min) with check plan proof=false, browser=checkout. Phases: install 50s, source 255s, local-stack 220s, backend-scripts 293s. Backend units: 5722 passed, 0 failed. Browser results: stateful 27, zero unexpected and zero flaky. Not required by the change plan

Not run, by the change plan: multichannel stock proof (no backend runtime change); non-checkout browser specs (no backend or storefront change); cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261226T111037Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:1a3aa9936c6a445b28981487d89b416c01ba92dd6abb15b1d5deb8de86cd57b8
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:96c1f3c1472f9d21348a0cc78edf00b528403019e0283a30d98fd5c03684ad85 (afa9f1d41c6c25480ed7b712d857178acdad45fc), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (cc3ec72a0b652fd12c979038f6caa2df9e0a8c6e). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-26T11:23:13Z; live verification pending.

## Verified completion

At 2026-12-26T11:25:34Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1a3aa9936c6a445b28981487d89b416c01ba92dd6abb15b1d5deb8de86cd57b8, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-26T11:26:01Z three consecutive uncached checks confirmed the exact backend and storefront identities.
