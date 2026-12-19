# One-off release: Shelf items name unlinked eBay sales; link suggested listings; Claude lane auction guidance

Owner linked 11 obvious listings by hand

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 8fab4c2031074ebc6caa05f4fd62ec9ba78f9951 (archive SHA-256 757334adf3881c205c70cca248b82058dfc9b082cbc42e852308eac2cebe4c82); commits since the live backend:

- 8fab4c20 test: unlinked-listing pair text matches the 60-character title cut
- ff0c5189 Claude lane: say how to read a waiting-auctions item
- 2c908abd To-do: one press links unlinked eBay listings to their suggested products
- c48eee45 To-do: shelf differences name unlinked eBay sales behind them

## Exact-source validation

Home VM validation passed from 2026-12-19T20:58:48Z to 2026-12-19T21:11:50Z (13 min) with check plan proof=true, browser=functional. Phases: install 52s, source 252s, proof-standard-a 393s, backend-scripts 422s, proof-standard-b 425s, proof-recovery 460s, local-stack 478s, proof-inventory 0s. Backend units: 5792 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T205805Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:9bfe09a55ddfae6b35646aa359be5bd6a1e47caa89bb0b8e7c795820e965d7a9
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:da252599771a77e064ab2f3bc5312f6f858b7bfb6f781e851f708d1b42723597 (586cf3688da8f54acec36abd1b25b3694a3b9302), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T21:13:43Z; live verification pending.

## Verified completion

At 2026-12-19T21:15:36Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9bfe09a55ddfae6b35646aa359be5bd6a1e47caa89bb0b8e7c795820e965d7a9, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T21:16:01Z three consecutive uncached checks confirmed the exact backend and storefront identities.
