# One-off release: List stock gives eBay a Why line

eBay showed 3,600 not set up with no reason; the Not on eBay counts now show: mostly waiting for a slot, 173 needing review, 107 old closed.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source b4edb02dcd237f93366f8502d68eb6b89432f168 (archive SHA-256 e37c9a3299a9c4c70cc24b1e21804b3335ece06de942fd691f574ce256c3ebb5); commits since the live backend:

- b4edb02d feat: List stock gives eBay a Why line from the Not on eBay reasons

## Exact-source validation

Home VM validation passed from 2026-12-16T05:55:01Z to 2026-12-16T06:07:19Z (12 min) with check plan proof=true, browser=functional. Phases: install 49s, source 230s, proof-standard-a 394s, backend-scripts 406s, proof-standard-b 409s, proof-recovery 445s, local-stack 459s, proof-inventory 0s. Backend units: 5443 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T055421Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:2ac07dcffe89206c9b5daed9bd843ce863fa01d3f430b1eb8b577cf3387185e2
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fdc26e8d9c57426eaef0dfc25074e1589d6ee69a46fe7c12c04b921d8d7f3476 (d550346f75afecdec6875e0ca5888bc542732b81), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T06:12:23Z; live verification pending.

## Verified completion

At 2026-12-16T06:14:34Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:2ac07dcffe89206c9b5daed9bd843ce863fa01d3f430b1eb8b577cf3387185e2, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T06:15:11Z three consecutive uncached checks confirmed the exact backend and storefront identities.
