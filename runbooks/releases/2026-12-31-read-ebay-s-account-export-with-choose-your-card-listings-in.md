# One-off release: Read eBay's account export with choose-your-card listings in it

The export with 3,300 choices went past the size limits, so no new eBay listing could go up

Owner approval: "Owner, 30 Dec 2026: Re-instate the 15 minute loop, reaching out to other sessions to keep them moving & orchestrating releases. Owner, 30 Dec 2026: Make sure we use ALL the listing slots this month, which ends tomorrow". Exact main source dfda8a150d37febb088077f823cdec2cabc8d348 (archive SHA-256 65031083353e1710348789cc74b17cd99d716d605814bc5fc842e502d3c54f5a); commits since the live backend:

- dfda8a15 fix(ebay): read the account export with choose-your-card listings in it

## Exact-source validation

Home VM validation passed from 2026-12-31T14:05:01Z to 2026-12-31T14:18:37Z (14 min) with check plan proof=true, browser=functional. Phases: install 57s, source 256s, proof-standard-a 399s, proof-recovery 418s, proof-standard-b 436s, backend-scripts 446s, local-stack 503s, proof-inventory 0s. Backend units: 5939 passed, 0 failed. Browser results: stateful 42, readonly 53, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261231T140417Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:e25bc141b11fa1f08483fc3134496a72380f6cdb9364b5651eaf0b933533f612
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:0aba419c5b2b2fece8b697c4becf4854c7b06ee7051e826e9ae90252d9dcc67c (c4eba6c7297c97380e0a585ea0d846e75e0b3ca1), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (e9b5ef6f1fceae0cc760814232975f6b02e05c48). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-31T14:21:19Z; live verification pending.

## Verified completion

At 2026-12-31T14:23:16Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e25bc141b11fa1f08483fc3134496a72380f6cdb9364b5651eaf0b933533f612, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-31T14:23:37Z three consecutive uncached checks confirmed the exact backend and storefront identities.
