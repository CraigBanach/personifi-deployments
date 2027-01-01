# One-off release: Small pictures no longer stop stock changes on a set listing

eBay refuses every change to the Streets of New Capenna set listing, so buyers can still pick two sold cards

Owner approval: "Owner, 30 Dec 2026: Re-instate the 15 minute loop, reaching out to other sessions to keep them moving & orchestrating releases". Exact main source fde381f0f2bf1afb8fd7398b32946c1eefd6370a (archive SHA-256 9714b7a0a2ebb2b55f0e276325b8b2c0589b0886dbed6101fdb5ca44d6795f1d); commits since the live backend:

- fde381f0 fix(ebay): small pictures no longer stop stock changes on a set listing

## Exact-source validation

Home VM validation passed from 2027-01-01T08:25:25Z to 2027-01-01T08:39:12Z (14 min) with check plan proof=true, browser=functional. Phases: install 70s, source 257s, proof-standard-a 384s, proof-recovery 418s, proof-standard-b 431s, backend-scripts 449s, local-stack 499s, proof-inventory 0s. Backend units: 5946 passed, 0 failed. Browser results: stateful 42, readonly 53, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20270101T082444Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:42a6d78cacdad0e3398692f3881dcbc8338e14bd814cf17d87763f23e4630632
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fcb716739ab4eaf8e96a059295fae696bb0e9862ea301ab2eb0f7803f7a7c051 (99882186c68c96960bcb0c113f152e1733441d8a), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (e9b5ef6f1fceae0cc760814232975f6b02e05c48). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2027-01-01T08:42:05Z; live verification pending.

## Verified completion

At 2027-01-01T08:43:49Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:42a6d78cacdad0e3398692f3881dcbc8338e14bd814cf17d87763f23e4630632, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2027-01-01T08:44:23Z three consecutive uncached checks confirmed the exact backend and storefront identities.
