# One-off release: Deliveries confirm without a shelf count

The owner does not want the shelf count box; counting on the product page now keeps costs right

Owner approval: "Owner, 31 Dec 2026: I don't want thsi how many were on the shelf input when confirming. Owner, 30 Dec 2026: Re-instate the 15 minute loop, reaching out to other sessions to keep them moving & orchestrating releases". Exact main source 02ef27ab90d4a869da69e768e6a56ae9d2aef914 (archive SHA-256 73aba5272b5d1504431565a34cf135273d7e1c85f84e1c9be26ad5cea4224bc0); commits since the live backend:

- 02ef27ab fix(purchases): deliveries confirm without a shelf count; counting on the product page keeps costs right

## Exact-source validation

Home VM validation passed from 2026-12-31T14:26:34Z to 2026-12-31T14:40:15Z (14 min) with check plan proof=true, browser=functional. Phases: install 57s, source 257s, proof-standard-a 393s, proof-recovery 419s, proof-standard-b 436s, backend-scripts 456s, local-stack 505s, proof-inventory 0s. Backend units: 5940 passed, 0 failed. Browser results: stateful 42, readonly 53, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261231T142554Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:588da7163f4c5ec3c5746d82c37f97c6f2bb6763acadc5bb0a18065cccdc30b4
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e25bc141b11fa1f08483fc3134496a72380f6cdb9364b5651eaf0b933533f612 (dfda8a150d37febb088077f823cdec2cabc8d348), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (e9b5ef6f1fceae0cc760814232975f6b02e05c48). This release includes migrations (apps/backend/src/modules/purchasing/migrations/Migration20261231143000SealedShelfCorrections.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-31T14:42:51Z; live verification pending.

## Verified completion

At 2026-12-31T14:44:59Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:588da7163f4c5ec3c5746d82c37f97c6f2bb6763acadc5bb0a18065cccdc30b4, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-31T14:45:40Z three consecutive uncached checks confirmed the exact backend and storefront identities.
