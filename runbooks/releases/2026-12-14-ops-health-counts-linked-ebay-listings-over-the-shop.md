# One-off release: Ops health counts linked eBay listings over the shop

Ops health reports owner-linked old eBay listings that show more than the shop has (the native over-showing count cannot see them).

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source fae6a27d8703a187cae5fdc1b57efc97e14ebd86 (archive SHA-256 ab52dec66481baf908aad41f58372a29b8b3ecf3756bfcf23adc15b6d62af309); commits since the live backend:

- fae6a27d feat: ops health counts linked eBay listings showing more than the shop has

## Exact-source validation

Home VM validation passed from 2026-12-14T21:37:04Z to 2026-12-14T21:49:14Z (12 min) with check plan proof=true, browser=functional. Phases: install 52s, source 223s, proof-standard-a 392s, proof-standard-b 408s, backend-scripts 412s, proof-recovery 446s, local-stack 455s, proof-inventory 0s. Backend units: 5375 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T213624Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:ef8737deb94266350c7e2dcb0ddc9ef7943f676f08bb7087dab42fbc5ef33231
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1b01396ac83c587ec4952fe64202d6b571ffc5f26ad2f677aefced7ebc92b932 (5731e02f9aed0d23990f91bb01cebeda406de652), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T21:51:21Z; live verification pending.

## Verified completion

At 2026-12-14T21:53:29Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ef8737deb94266350c7e2dcb0ddc9ef7943f676f08bb7087dab42fbc5ef33231, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T21:54:09Z three consecutive uncached checks confirmed the exact backend and storefront identities.
