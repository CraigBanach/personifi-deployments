# One-off release: Remove the old minute eBay stock push (phase 6)

eBay stock is on the new core since 9 Dec; the old minute push already returned new_engine and did nothing. Also carries e496e470 (eBay-refused listing updates are resent).

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 1bf1be5259ff4b4093b977ca4590ac1b882dfcff (archive SHA-256 179d39ed325cc99fb2e8e05c24e29497219e670462839241f711bbefceccc92d); commits since the live backend:

- 1bf1be52 refactor: remove the old minute eBay stock push
- e496e470 fix: a listing eBay refused to update keeps being resent until eBay accepts it

## Exact-source validation

Home VM validation passed from 2026-12-16T00:01:49Z to 2026-12-16T00:16:02Z (14 min) with check plan proof=true, browser=functional. Phases: install 54s, source 280s, proof-standard-a 447s, proof-standard-b 465s, backend-scripts 470s, proof-recovery 508s, local-stack 518s, proof-inventory 0s. Backend units: 5427 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T000109Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:dd6bc8b4be797726e0bc5f90fba6ff4a7ab81ba51ff977aee96d68fee2a38e54
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:612f90e2554523f4cbbed964d25e3cb7b723c4ba73e378610d7041013d782c35 (c3fdfa8dcd9a0e23f955dd8fc3f2da424b3e6c16), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T00:18:13Z; live verification pending.

## Verified completion

At 2026-12-16T00:19:55Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:dd6bc8b4be797726e0bc5f90fba6ff4a7ab81ba51ff977aee96d68fee2a38e54, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T00:20:31Z three consecutive uncached checks confirmed the exact backend and storefront identities.
