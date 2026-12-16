# One-off release: List stock links Why to where matches are made

Each marketplace Why line on List stock links to its matching screen: CardTrader Mappings, Cardmarket Matching, CardNexus.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source e09289a751122d6e61adfb8f3337f6631cd4503f (archive SHA-256 70e91931b408e448e3111e3674ab14a8c31d2515328ef2fdaec73ac7ff28d634); commits since the live backend:

- e09289a7 feat: List stock links each marketplace's Why line to where its matches are made

## Exact-source validation

Home VM validation passed from 2026-12-16T01:59:25Z to 2026-12-16T02:08:40Z (9 min) with check plan proof=false, browser=checkout. Phases: install 49s, source 229s, local-stack 196s, backend-scripts 275s. Backend units: 5434 passed, 0 failed. Browser results: stateful 27, zero unexpected and zero flaky. Not required by the change plan

Not run, by the change plan: multichannel stock proof (no backend runtime change); non-checkout browser specs (no backend or storefront change); cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T015845Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:b853b8cab8ff53c27484839dc694ad550afd9c3c0d4424f5ca6a1060f28db0f7
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:784025f5d8c2c3bfdf01336468610d4072ccc9644d23c05e1c4a8cb38db53d2e (0529cf003670c62805c6733a31d7907f28917e1a), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T02:10:39Z; live verification pending.

## Verified completion

At 2026-12-16T02:13:11Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b853b8cab8ff53c27484839dc694ad550afd9c3c0d4424f5ca6a1060f28db0f7, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T02:13:27Z three consecutive uncached checks confirmed the exact backend and storefront identities.
