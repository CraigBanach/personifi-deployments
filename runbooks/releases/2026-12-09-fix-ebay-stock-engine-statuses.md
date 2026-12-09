# One-off release: Fix eBay stock engine statuses

The eBay stock engine fails every run since the owner switched it on at 09:06 (status check constraint), so eBay quantities are not updated. 64e83204 uses the table's allowed statuses.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 64e83204a7aa44d5c7bcece85914e700c91e1a66 (archive SHA-256 d6a5a473dcef724f7bedb4121e8f65deaceab7cb61a84283cebecd147dcb347e); commits since the live backend:

- 64e83204 fix: eBay stock engine uses the listing table's own statuses

## Exact-source validation

Home VM validation passed from 2026-12-09T09:13:38Z to 2026-12-09T09:38:21Z (25 min) with check plan proof=true, browser=functional. Phases: install 56s, source 343s, local-stack 429s, backend-scripts 278s, proof-standard-a 263s, proof-standard-b 249s, proof-recovery 290s, proof-inventory 0s. Backend units: 5308 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T091258Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:145ee734bf0c14980d5f83a03c01123a0aa2eb469fbc1a14d12a6ff4a8895715
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:31de761f9fdc4275fb5aacc6c26117ee62a5b0b9155d56e0e57497edf4f1db45 (06b5098c7f96f8cd0994db8dface77869d4247d2), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T09:43:34Z; live verification pending.

## Verified completion

At 2026-12-09T09:48:03Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:145ee734bf0c14980d5f83a03c01123a0aa2eb469fbc1a14d12a6ff4a8895715, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T09:48:24Z three consecutive uncached checks confirmed the exact backend and storefront identities.
