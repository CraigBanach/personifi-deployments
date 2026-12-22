# One-off release: CardBid channel (off until set up)

Owner signed up to CardBid on 22 Dec and asked for it like the other channels: home worker lists Pokemon and Magic singles in euros and turns CardBid orders into Medusa orders. Ships switched off with a limit of 0.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 7b3f1e28d9169574ce3fa1917b93a197d54a7006 (archive SHA-256 ebf8b153b898d305391d3102c809f37fef12aae63a95332eb4728eb96dd5df8e); commits since the live backend:

- 7b3f1e28 fix(cardbid): strip leading zeros without a ? (knex binding)
- 690f7f2f feat(cardbid): sell on CardBid (EU, euros) through a home worker
- bf7e8fe4 Cardmarket split sales of a product listed in two finishes match by census drop

## Exact-source validation

Home VM validation passed from 2026-12-22T15:57:20Z to 2026-12-22T16:10:04Z (13 min) with check plan proof=true, browser=functional. Phases: install 56s, source 237s, proof-standard-a 382s, proof-recovery 405s, backend-scripts 416s, proof-standard-b 418s, local-stack 470s, proof-inventory 0s. Backend units: 5659 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261222T155640Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:dbc3bf9e1b3c7a7907c995f9bb7de501e4864acacfb10310c9246ca8e65bc853
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e5671eafae5a17ad65bf5a1e360aa652e7ac4e8eac4939d43eb1653a1df338a1 (9e39d0573253ef06d4af8edd27df6913024c4471), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261222140000CardbidChannel.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-22T16:12:15Z; live verification pending.

## Verified completion

At 2026-12-22T16:14:57Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:dbc3bf9e1b3c7a7907c995f9bb7de501e4864acacfb10310c9246ca8e65bc853, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-22T16:15:34Z three consecutive uncached checks confirmed the exact backend and storefront identities.
