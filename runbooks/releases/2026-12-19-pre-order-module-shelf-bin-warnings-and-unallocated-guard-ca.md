# One-off release: Pre-order module; shelf bin warnings and Unallocated guard; Cardmarket refused-card status and retry

Pre-orders get their own records; bins drift blocked a delivery; Cardmarket refusals need a recorded reason

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source b15d05de35204bac624a874bac548d40787d2840 (archive SHA-256 96483507f06f5520727e35343b0540c59fe0969748acc727767088945ec7a6d0); commits since the live backend:

- b15d05de test: the Unallocated guard runs with the coordinator mocked, so nothing resolves
- fd240e93 To-do shelf bins item: the same fix steps as the product page
- 939bd428 Stock locations: refuse saving the Unallocated row with a quantity
- 207c3ac1 Cardmarket Unconfirmed listings: a button to try the repeat failures once more
- 21013715 test: the purchasing HTTP proof app loads the preorder module
- 4a3bd900 test: type the sealed shelf warning mock's arguments
- 810790eb Product page: say plainly when stock and shelf bins disagree, and how to fix it
- 428d0af3 Sealed deliveries: warn on the line when bins and stock already differ
- 982d51e9 test: purchasing Postgres fixtures create preorder_variant
- e6d5d432 test: Cardmarket refused-card wording follows a349fc87
- 6aed14be Cardmarket: keep and show the HTTP status of a refused bulk listing request
- a349fc87 Cardmarket unconfirmed: claim no cause for cards refused in a listed set
- 77769ee3 Cardmarket unconfirmed: stop calling rejected cards a set not yet on sale
- 32ba640a Pack screen: To pick help says to pick before fulfilling
- 64b259d6 Order page: warn to pick before fulfilling
- 8365856f fix: restore work that the pre-order module commit undid
- ac835932 feat(preorders): a pre-order module with per-order records, following Medusa's tutorial

## Exact-source validation

Home VM validation passed from 2026-12-19T14:03:28Z to 2026-12-19T14:19:44Z (16 min) with check plan proof=true, browser=full. Phases: install 52s, source 277s, backend-scripts 473s, proof-standard-a 481s, proof-standard-b 512s, proof-recovery 543s, local-stack 646s, proof-inventory 0s. Backend units: 5772 passed, 0 failed. Browser results: stateful 39, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261219T140245Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:d679de7b85310a30afad14e81f8e8919170152ebed5d071804e73d84f3521052
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:02c27f9ecfe87adc496148c5dfd10824036ca1472368c09cf19dd5aa8020e4fc (c97604cea44cd2fe29209ea1043bdae68978be28), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:f2b3b311fe09846fdb61f7b89956db39f72307a0cf3a59ad9b5a57c6c516d49e (9ae702fadd884d367af5221261d9e2c81ccb8ab8). This release includes migrations (apps/backend/src/modules/preorder/migrations/Migration20261219100000PreorderTables.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T14:22:51Z; live verification pending.

## Verified completion

At 2026-12-19T14:25:55Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:d679de7b85310a30afad14e81f8e8919170152ebed5d071804e73d84f3521052, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T14:26:10Z three consecutive uncached checks confirmed the exact backend and storefront identities.
