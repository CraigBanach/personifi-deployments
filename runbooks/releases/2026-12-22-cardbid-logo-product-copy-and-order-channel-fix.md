# One-off release: CardBid logo, product copy and order channel fix

Owner asked for the CardBid logo everywhere and for products in the empty CardBid channel: adds CardBid icon, a link-only product copy control, and points orders at the owner CardBid channel (setup made a duplicate).

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source a252b1d95174054c61c842b2a2f2b222b4dc88d3 (archive SHA-256 be734b87e28af4fc77883fb2ca48d230e6f47326a45b75e20e46127eaa510c11); commits since the live backend:

- a252b1d9 feat(cardbid): copy products into CardBid's channel safely; orders into the owner's CardBid channel
- dccf984d feat(cardbid): CardBid's own logo in the admin
- 642a1e7e docs(cardbid): signed-in API, draft listing flow, SKU ownership, sealed matching

## Exact-source validation

Home VM validation passed from 2026-12-22T18:31:02Z to 2026-12-22T18:43:52Z (13 min) with check plan proof=true, browser=functional. Phases: install 52s, source 245s, proof-standard-a 381s, proof-recovery 408s, backend-scripts 421s, proof-standard-b 422s, local-stack 471s, proof-inventory 0s. Backend units: 5664 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261222T183022Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:54eca15f8102d5882e1c6fc3d99f3746dae02e32496fa6fdd9dfa641e9f2b241
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:afd9a44db5b6bbcf133434ce9417db3d6c75ff34081ff267b9120aa3e524077b (927a094aef79c289bad87a65fb84fee3ad38bd2b), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261222190000CardbidOrderChannel.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-22T18:46:02Z; live verification pending.

## Verified completion

At 2026-12-22T18:48:27Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:54eca15f8102d5882e1c6fc3d99f3746dae02e32496fa6fdd9dfa641e9f2b241, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-22T18:48:50Z three consecutive uncached checks confirmed the exact backend and storefront identities.
