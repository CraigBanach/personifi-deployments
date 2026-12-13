# One-off release: Settle a Cardmarket order Sent there and shipped here (256)

Cardmarket #256 was Sent on Cardmarket since 29 Nov and marked shipped in Medusa on 13 Dec, but with no Click & Drop posting its old-code attachment stayed unsettled until the buyer marks it Arrived, which blocks removing the old Cardmarket order code. The settlement sweep now records a shipment when Cardmarket shows Sent or Arrived and the order's one live fulfillment is already shipped; it creates no fulfillment.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 9fa6dd6b4d5df9b638aacba73148072b2720573c (archive SHA-256 859e4d8bc7fd65b22d2a62d4dfa1e9420324110ff41c7421bf1c00081b9c593e); commits since the live backend:

- 9fa6dd6b feat: settle a Cardmarket order Sent there and already shipped here

## Exact-source validation

Home VM validation passed from 2026-12-13T19:49:51Z to 2026-12-13T20:02:17Z (12 min) with check plan proof=true, browser=functional. Phases: install 53s, source 227s, proof-standard-b 409s, proof-standard-a 413s, backend-scripts 426s, proof-recovery 448s, local-stack 465s, proof-inventory 0s. Backend units: 5413 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261213T194912Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:9b5b642437f5ced29ed85a8d5e2750cb98ff4d740d20ece8c8cbfffc11ef2f34
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7b60322db407f83b53e6dd1007b5480364d71a47e64b9a985eb12dac48893562 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-13T20:06:50Z; live verification pending.

## Verified completion

At 2026-12-13T20:08:44Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9b5b642437f5ced29ed85a8d5e2750cb98ff4d740d20ece8c8cbfffc11ef2f34, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-13T20:09:08Z three consecutive uncached checks confirmed the exact backend and storefront identities.
