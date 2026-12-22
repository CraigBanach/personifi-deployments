# One-off release: CardBid double-sided token matching

15 Hobbit double-sided tokens never matched CardBid: CardBid numbers them 1 // 10, kept as 1 with a space. Keys both sides by both faces and rekeys stored tokens.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source b1d823e0eba83fd8300208276978f014c3f0ddf1 (archive SHA-256 0c8b1676049d5990f5a6fdabb59a34ffb298700911d27b823cafd2bc235e9051); commits since the live backend:

- b1d823e0 test(cardbid): stale token keys read as number_unknown
- 0d622be3 fix(cardbid): match double-sided tokens by both faces' numbers
- 1048d572 feat(pick-run): show set, collector number and language on every pick line

## Exact-source validation

Home VM validation passed from 2026-12-22T19:52:55Z to 2026-12-22T20:05:44Z (13 min) with check plan proof=true, browser=functional. Phases: install 55s, source 239s, proof-standard-a 390s, proof-recovery 411s, backend-scripts 416s, proof-standard-b 426s, local-stack 475s, proof-inventory 0s. Backend units: 5667 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261222T195212Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:72924ae8934256eb1054a4c5ddc3a7cf1d4fc24bb2cb03a4fd7998d1ed983254
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:54eca15f8102d5882e1c6fc3d99f3746dae02e32496fa6fdd9dfa641e9f2b241 (a252b1d95174054c61c842b2a2f2b222b4dc88d3), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261222200000CardbidTokenNumbers.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-22T20:07:48Z; live verification pending.

## Verified completion

At 2026-12-22T20:09:54Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:72924ae8934256eb1054a4c5ddc3a7cf1d4fc24bb2cb03a4fd7998d1ed983254, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-22T20:10:36Z three consecutive uncached checks confirmed the exact backend and storefront identities.
