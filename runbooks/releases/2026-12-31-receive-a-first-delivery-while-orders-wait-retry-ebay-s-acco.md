# One-off release: Receive a first delivery while orders wait; retry eBay's account export

The owner's Stellar Crown delivery is refused, and one eBay timeout spent the day's 51 listings on one card

Owner approval: "Owner, 30 Dec 2026: Re-instate the 15 minute loop, reaching out to other sessions to keep them moving & orchestrating releases. Owner, 31 Dec 2026, on the refused delivery: STill not worknig". Exact main source c4eba6c7297c97380e0a585ea0d846e75e0b3ca1 (archive SHA-256 70d777fa3e8a1747a4ca62401bf8f14b1b3df0db1d51a1911960bae1eca59ec6); commits since the live backend:

- c4eba6c7 fix(purchases): receive a first delivery while orders wait, with the real shelf count
- 869efbfa fix(ebay): a failed account export no longer spends the day's listings; new unmatched orders are not urgent at once

## Exact-source validation

Home VM validation passed from 2026-12-31T13:32:49Z to 2026-12-31T13:46:22Z (14 min) with check plan proof=true, browser=functional. Phases: install 53s, source 257s, proof-standard-a 395s, proof-recovery 415s, proof-standard-b 425s, backend-scripts 450s, local-stack 501s, proof-inventory 0s. Backend units: 5938 passed, 0 failed. Browser results: stateful 42, readonly 53, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261231T133210Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:0aba419c5b2b2fece8b697c4becf4854c7b06ee7051e826e9ae90252d9dcc67c
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f6edb950c4fd1b2b48fa644a7a21a0d5581ed247c6a74deb4e5768f4459e530a (961ec20b9d06d2252578e6e910c7c3dfbb324a71), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (e9b5ef6f1fceae0cc760814232975f6b02e05c48). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-31T13:49:13Z; live verification pending.

## Verified completion

At 2026-12-31T13:51:43Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:0aba419c5b2b2fece8b697c4becf4854c7b06ee7051e826e9ae90252d9dcc67c, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-31T13:52:02Z three consecutive uncached checks confirmed the exact backend and storefront identities.
