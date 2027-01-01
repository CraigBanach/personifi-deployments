# One-off release: Published eBay listings with a general warning are not held

The first Yu-Gi-Oh! single and three Pokemon cards were live on eBay but held for review

Owner approval: "Owner, 30 Dec 2026: Re-instate the 15 minute loop, reaching out to other sessions to keep them moving & orchestrating releases". Exact main source 99882186c68c96960bcb0c113f152e1733441d8a (archive SHA-256 3c209c6211fc8d6db4cb1fea7a7bfe5439ccdadb2c5784f218c6064cf56423c3); commits since the live backend:

- 99882186 fix(ebay): a published listing with eBay's general warning is not held for review

## Exact-source validation

Home VM validation passed from 2027-01-01T01:04:52Z to 2027-01-01T01:18:25Z (14 min) with check plan proof=true, browser=functional. Phases: install 56s, source 256s, proof-standard-a 391s, proof-recovery 406s, proof-standard-b 429s, backend-scripts 444s, local-stack 500s, proof-inventory 1s. Backend units: 5946 passed, 0 failed. Browser results: stateful 42, readonly 53, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20270101T010412Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:fcb716739ab4eaf8e96a059295fae696bb0e9862ea301ab2eb0f7803f7a7c051
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e6744adb5dd75148ad8fb4de9c2c4d084fad0162c7db06cb55a6f32401a69ebe (fe2f6b3f8c9fff2ed425f08aaee8f49ac64c47fe), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (e9b5ef6f1fceae0cc760814232975f6b02e05c48). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2027-01-01T03:17:25Z; live verification pending.

## Verified completion

At 2027-01-01T03:19:43Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fcb716739ab4eaf8e96a059295fae696bb0e9862ea301ab2eb0f7803f7a7c051, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2027-01-01T03:20:13Z three consecutive uncached checks confirmed the exact backend and storefront identities.
