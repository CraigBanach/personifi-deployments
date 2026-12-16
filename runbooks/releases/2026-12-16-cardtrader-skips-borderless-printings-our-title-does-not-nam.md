# One-off release: CardTrader skips borderless printings our title does not name

All Will Be One Cat token was skipped as ambiguous beside its borderless printing.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 641f4f9020341996a5a7c99de103c412d5a56afe (archive SHA-256 4aec837f6a716d6cc8cdd5e5eac90cae2c110ba20f731726668365f3a157e08d); commits since the live backend:

- 641f4f90 fix(cardtrader): a treatment our title doesn't name is another printing

## Exact-source validation

Home VM validation passed from 2026-12-16T14:34:50Z to 2026-12-16T14:49:36Z (15 min) with check plan proof=true, browser=functional. Phases: install 52s, source 286s, proof-standard-a 476s, backend-scripts 494s, proof-standard-b 495s, proof-recovery 528s, local-stack 547s, proof-inventory 0s. Backend units: 5463 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T143411Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:e20faee43f4177832329e2affab739614cc8a8dd4bef82e97e80c057e7ea7daa
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:49e7c09e766f3f7fd8c6ce41c9e5281c9b464d64520c1bf4fb11ce8812f2194b (3a366c8858ec5ef4808467cc30aa79c2ccb3fe1b), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T14:51:42Z; live verification pending.

## Verified completion

At 2026-12-16T14:53:35Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e20faee43f4177832329e2affab739614cc8a8dd4bef82e97e80c057e7ea7daa, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T14:53:59Z three consecutive uncached checks confirmed the exact backend and storefront identities.
