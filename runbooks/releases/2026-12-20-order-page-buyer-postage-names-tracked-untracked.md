# One-off release: Order page Buyer postage names tracked/untracked

#382 showed only CardTrader postage

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 27a62b374d2be45ea3463c17e14100d11c6bd495 (archive SHA-256 41bf0cf3d50a844c5f8ddca9299dcb3feb088e77045a65fbfe57937c6b6e5458); commits since the live backend:

- 27a62b37 fix(pack): a no-service Click & Drop note names the postage the buyer paid for
- 975afc54 fix(order page): Buyer postage names tracked or untracked for marketplace orders

## Exact-source validation

Home VM validation passed from 2026-12-20T03:29:45Z to 2026-12-20T03:42:32Z (13 min) with check plan proof=true, browser=functional. Phases: install 52s, source 242s, proof-standard-a 375s, proof-recovery 409s, proof-standard-b 416s, backend-scripts 416s, local-stack 471s, proof-inventory 0s. Backend units: 5663 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 579 passed exactly once (232 standard-a, 194 standard-b, 153 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261220T032904Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:14f1590a95aa5aeb8ef64ecb30c6eaa1314ce42cdce6d561422a5bb064e6766d
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e4d092482ad1c47bf06baa0a6ce2f72fcae35c6267f3afa641661968af31062b (17f3b8afb4204f01c0e874820ba33fd9582a6efd), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-20T03:44:39Z; live verification pending.

## Verified completion

At 2026-12-20T03:46:42Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:14f1590a95aa5aeb8ef64ecb30c6eaa1314ce42cdce6d561422a5bb064e6766d, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-20T03:46:57Z three consecutive uncached checks confirmed the exact backend and storefront identities.
