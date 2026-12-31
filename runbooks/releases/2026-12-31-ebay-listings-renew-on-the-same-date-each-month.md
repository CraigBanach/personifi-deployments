# One-off release: eBay listings renew on the same date each month

The shop assumed 30-day renewals, so it miscounted slots and ended some listings days early

Owner approval: "Owner, 30 Dec 2026: Re-instate the 15 minute loop, reaching out to other sessions to keep them moving & orchestrating releases. Owner, 30 Dec 2026: Make sure we use ALL the listing slots this month, which ends tomorrow". Exact main source fe2f6b3f8c9fff2ed425f08aaee8f49ac64c47fe (archive SHA-256 3a1e2125665e21682aae42599a3544368b1c4cf66091edbd266622b2ef78072d); commits since the live backend:

- fe2f6b3f fix(ebay): listings renew on the same date each month, not every 30 days

## Exact-source validation

Home VM validation passed from 2026-12-31T20:52:30Z to 2026-12-31T21:06:14Z (14 min) with check plan proof=true, browser=functional. Phases: install 54s, source 263s, proof-standard-a 390s, proof-recovery 408s, proof-standard-b 427s, backend-scripts 451s, local-stack 505s, proof-inventory 0s. Backend units: 5945 passed, 0 failed. Browser results: stateful 42, readonly 53, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261231T205149Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:e6744adb5dd75148ad8fb4de9c2c4d084fad0162c7db06cb55a6f32401a69ebe
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:4d1d7f0e36239fc6b60e4fa0033ef0d61451a6697ace3ed032976f12c5e891d0 (83a848767a93a43ecdcbf3d7a5d182ecc482425a), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (e9b5ef6f1fceae0cc760814232975f6b02e05c48). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-31T21:08:54Z; live verification pending.

## Verified completion

At 2026-12-31T21:11:09Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e6744adb5dd75148ad8fb4de9c2c4d084fad0162c7db06cb55a6f32401a69ebe, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-31T21:11:42Z three consecutive uncached checks confirmed the exact backend and storefront identities.
