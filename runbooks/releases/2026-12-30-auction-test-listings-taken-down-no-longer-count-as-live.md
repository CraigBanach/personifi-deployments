# One-off release: Auction test: listings taken down no longer count as live

Cards whose eBay listing was taken down are no longer recorded as having their own listing, so the starting-price test results are right

Owner approval: "Owner in chat, 30 Dec 2026, standing instruction: 'Re-instate the 15 minute loop, reaching out to other sessions to keep them moving & orchestrating releases'. This fix comes from the owner-requested check of the 30 Dec auction batch and was reported to the owner in chat". Exact main source 961ec20b9d06d2252578e6e910c7c3dfbb324a71 (archive SHA-256 619d0b8a03495be14c777c3b943564bf8909fd8d9b43564af9e2125cf56725b8); commits since the live backend:

- 961ec20b fix(ebay): a listing taken down no longer counts as a card's own when choosing auctions
- 98cf3e42 docs: set listing logos, cards and lowest price

## Exact-source validation

Home VM validation passed from 2026-12-30T21:03:01Z to 2026-12-30T21:16:33Z (14 min) with check plan proof=true, browser=functional. Phases: install 53s, source 259s, proof-standard-a 396s, proof-recovery 412s, proof-standard-b 431s, backend-scripts 444s, local-stack 498s, proof-inventory 0s. Backend units: 5935 passed, 0 failed. Browser results: stateful 42, readonly 53, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261230T210222Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:f6edb950c4fd1b2b48fa644a7a21a0d5581ed247c6a74deb4e5768f4459e530a
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:91f6c729f213fb7e8a889c01928c7152a40336d42efb9336cd6c0cda6f7060f7 (8564e041d33817fd3c53c68fbeae8cd9249a5a1f), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (e9b5ef6f1fceae0cc760814232975f6b02e05c48). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-30T21:18:57Z; live verification pending.

## Verified completion

At 2026-12-30T21:21:45Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f6edb950c4fd1b2b48fa644a7a21a0d5581ed247c6a74deb4e5768f4459e530a, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-30T21:22:16Z three consecutive uncached checks confirmed the exact backend and storefront identities.
