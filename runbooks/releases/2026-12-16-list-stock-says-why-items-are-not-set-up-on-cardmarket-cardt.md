# One-off release: List stock says why items are not set up on Cardmarket, CardTrader, CardNexus

List stock showed 304 Cardmarket, 197 CardTrader and 321 CardNexus in-stock items not set up with no reason. Each now shows a Why line from the matching records. Read-only.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 0529cf003670c62805c6733a31d7907f28917e1a (archive SHA-256 11e73525b043aaf82de77ccd60d202646500afe8b894cae740fe7a8a94ac2d7c); commits since the live backend:

- 0529cf00 feat: List stock says why in-stock items are not set up on Cardmarket, CardTrader and CardNexus
- b77e403c docs: phase 6 branch heads after the stock-push merge (16 Dec)

## Exact-source validation

Home VM validation passed from 2026-12-16T01:40:10Z to 2026-12-16T01:52:33Z (12 min) with check plan proof=true, browser=functional. Phases: install 54s, source 227s, proof-standard-a 397s, proof-standard-b 410s, backend-scripts 416s, proof-recovery 447s, local-stack 460s, proof-inventory 1s. Backend units: 5434 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T013930Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:784025f5d8c2c3bfdf01336468610d4072ccc9644d23c05e1c4a8cb38db53d2e
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:bd7ad780b00120583788517ba9a91db5e4fa98861d1245ef9b90b3b658df1df7 (ff3c92ae0538b991a61217cd4f566aa48970395f), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T01:54:32Z; live verification pending.

## Verified completion

At 2026-12-16T01:56:28Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:784025f5d8c2c3bfdf01336468610d4072ccc9644d23c05e1c4a8cb38db53d2e, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T01:56:50Z three consecutive uncached checks confirmed the exact backend and storefront identities.
