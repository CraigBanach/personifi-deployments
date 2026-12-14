# One-off release: Linked unmatched eBay listings ranked and ended like managed ones

Owner: treat linked eBay listings as managed. Linked listings map to their product, are ranked, ended when outranked or sold out in the shop, and duplicates of a live listing end at renewal.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 5a9c58a6aa4e8157bc9021120c64275279c11f45 (archive SHA-256 33dd5f879647586bbbba1f928d6accb98112eaca1fbbd90fd0d902e1d31c9c90); commits since the live backend:

- 5a9c58a6 feat: linked eBay listings: duplicates end at renewal; shop sold-out ends them
- f6644b10 feat: linked unmatched eBay listings are ranked and ended like managed ones
- 4bdb8ee3 fix(purchasing): past marketplace sales no longer block receiving stock

## Exact-source validation

Home VM validation passed from 2026-12-14T20:43:23Z to 2026-12-14T20:55:48Z (12 min) with check plan proof=true, browser=functional. Phases: install 52s, source 229s, proof-standard-a 400s, proof-standard-b 410s, backend-scripts 412s, proof-recovery 448s, local-stack 462s, proof-inventory 0s. Backend units: 5372 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T204245Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:0ab979e69f99f9b7f1ac482b710319ff7b65a812ef5379e15e83858c98b71abf
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:973924bf4006032e4733cde26920dea2200375bd2efb989180b4ac889a790996 (b0fc7d7405da8c1d7652114909343f2dae563c6f), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T20:57:46Z; live verification pending.

## Verified completion

At 2026-12-14T20:59:22Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:0ab979e69f99f9b7f1ac482b710319ff7b65a812ef5379e15e83858c98b71abf, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T21:00:04Z three consecutive uncached checks confirmed the exact backend and storefront identities.
