# One-off release: Unmatched eBay listings, Cardmarket unreadable orders, Today budget note

To-do: unmatched eBay listings renewing within a week and Cardmarket orders the worker cannot read (one since 11 Dec); exact-SKU suggestions and filter on Unmatched listings; Today budget note.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 65cd0ccaaf8d99940a6252122363d05b0c7993bd (archive SHA-256 ee0cc653ec4149abc5e891e77cac33534ea1254fbb25fe1b860920188a30c026); commits since the live backend:

- 65cd0cca feat: To-do names a Cardmarket order the home worker can't read
- 4ec040ba fix: no post or address to-do for eBay collection orders
- 048c7e54 test: Unmatched listings prefer the exact SKU a title spells
- 4daa2d17 test: Today's going-live line and the eBay budget note
- cb4300c3 feat: Today says when renewals fill the eBay budget, as the 07:05 summary does
- fadf8f2f fix: title SKU regexes lost their backslashes (4db5bcd0, not released)
- 5a19c932 feat: Unmatched eBay listings: exact shop match filter and row hint
- 4db5bcd0 feat: Unmatched eBay listings suggest the shop product whose SKU the title spells
- 1ed65d32 feat: To-do lists unmatched eBay listings that renew within a week
- 59f66743 docs: phase 6 inventory: settlement sweep goes last, shared packaging out of scope, shadows branch

## Exact-source validation

Home VM validation passed from 2026-12-14T17:57:47Z to 2026-12-14T18:10:14Z (12 min) with check plan proof=true, browser=functional. Phases: install 49s, source 224s, proof-standard-a 408s, proof-standard-b 423s, backend-scripts 424s, proof-recovery 458s, local-stack 473s, proof-inventory 0s. Backend units: 5366 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T175707Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:b9f6051f6d9a45f0b0ee329344fbf79ac536f13beaded85c9a22ac2fddc61257
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:2be45197e96eca96bc1e4ebc422fa4474798d74dc7e070401a222b63e0d78c1a (b5016effd13e470a2f61afad4e250666f3c58e6d), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T18:12:08Z; live verification pending.

## Verified completion

At 2026-12-14T18:13:54Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b9f6051f6d9a45f0b0ee329344fbf79ac536f13beaded85c9a22ac2fddc61257, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T18:14:26Z three consecutive uncached checks confirmed the exact backend and storefront identities.
