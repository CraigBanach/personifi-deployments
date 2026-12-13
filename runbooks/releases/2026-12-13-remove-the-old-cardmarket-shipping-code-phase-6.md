# One-off release: Remove the old Cardmarket shipping code (phase 6)

Every old-code Cardmarket order settled by 13 Dec and the old intake is gone; production has no unsettled old Cardmarket order, no parcel links, and one pushed Click & Drop row (FS256) whose order is already shipped. Removes the old attached-Cardmarket Click & Drop paths, parcel links, Record as posted, cancel-to-combine and the Cardmarket settlement closures (1296 lines); an old-code order already shipped records a later despatch only. Also bounds a storefront account test wait that flaked on 13 Dec. tsc baseline only; full unit suite green on the home server.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 22ae8f684bbce7dd8dbc242588626731a67945c2 (archive SHA-256 3f2c21fabdf5899ec1ae8f01987dd5f0283c4326a2ae9c221568d3dc005da4b0); commits since the live backend:

- 22ae8f68 refactor: remove the old Cardmarket shipping code (phase 6)
- 4ae32276 test: bound the account page's settle wait so a cold server cannot eat the test timeout

## Exact-source validation

Home VM validation passed from 2026-12-13T21:51:18Z to 2026-12-13T22:05:24Z (14 min) with check plan proof=true, browser=full. Phases: install 62s, source 224s, proof-standard-a 411s, proof-standard-b 431s, backend-scripts 434s, proof-recovery 457s, local-stack 559s, proof-inventory 0s. Backend units: 5339 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261213T215039Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:fb47a098cf5387630ffebeee63da6388b84b6abc5e18c02b07f70be3be2cf4fa
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:8f5d6ef9779a94560d870a8fbbe4f01f3ec779eb5a71a11ab7e5f4f5453adde6 (e88e9d776a36ff34f85dc11c3d8af5a6017588a5), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-13T22:10:01Z; live verification pending.

## Verified completion

At 2026-12-13T22:12:29Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fb47a098cf5387630ffebeee63da6388b84b6abc5e18c02b07f70be3be2cf4fa, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-13T22:12:49Z three consecutive uncached checks confirmed the exact backend and storefront identities.
