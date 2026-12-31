# One-off release: The Save listings left button works

The button on the eBay listing budget page could never be pressed

Owner approval: "Owner, 30 Dec 2026: Re-instate the 15 minute loop, reaching out to other sessions to keep them moving & orchestrating releases". Exact main source 83a848767a93a43ecdcbf3d7a5d182ecc482425a (archive SHA-256 6661137199e43382c48c5b0ceeb6abc676273e129ddb120a8e44431a802dccc4); commits since the live backend:

- 83a84876 fix(admin): the Save listings left button works

## Exact-source validation

Home VM validation passed from 2026-12-31T17:18:01Z to 2026-12-31T17:28:14Z (10 min) with check plan proof=false, browser=checkout. Phases: install 51s, source 260s, local-stack 222s, backend-scripts 302s. Backend units: 5940 passed, 0 failed. Browser results: stateful 28, zero unexpected and zero flaky. Not required by the change plan

Not run, by the change plan: multichannel stock proof (no backend runtime change); non-checkout browser specs (no backend or storefront change); cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261231T171719Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:4d1d7f0e36239fc6b60e4fa0033ef0d61451a6697ace3ed032976f12c5e891d0
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:588da7163f4c5ec3c5746d82c37f97c6f2bb6763acadc5bb0a18065cccdc30b4 (02ef27ab90d4a869da69e768e6a56ae9d2aef914), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (e9b5ef6f1fceae0cc760814232975f6b02e05c48). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-31T17:30:40Z; live verification pending.

## Verified completion

At 2026-12-31T17:31:59Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:4d1d7f0e36239fc6b60e4fa0033ef0d61451a6697ace3ed032976f12c5e891d0, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-31T17:32:28Z three consecutive uncached checks confirmed the exact backend and storefront identities.
