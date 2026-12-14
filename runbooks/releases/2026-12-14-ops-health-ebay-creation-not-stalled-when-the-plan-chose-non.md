# One-off release: Ops health: eBay creation not stalled when the plan chose none

Ops health said eBay creation stalled while renewals filled the budget; it now says why. Plus the per-page pill browser test fix.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source b0fc7d7405da8c1d7652114909343f2dae563c6f (archive SHA-256 7d5334b2954b859728e4eaf0312ddda4ac55ce3299932525f1ef9471ffcd32c3); commits since the live backend:

- b0fc7d74 fix: ops health doesn't call eBay creation stalled when the plan chose none
- 9c63a65f test: per-page pill test retries a pre-hydration click

## Exact-source validation

Home VM validation passed from 2026-12-14T20:18:59Z to 2026-12-14T20:32:49Z (14 min) with check plan proof=true, browser=full. Phases: install 51s, source 223s, proof-standard-a 411s, backend-scripts 424s, proof-standard-b 439s, proof-recovery 463s, local-stack 556s, proof-inventory 0s. Backend units: 5370 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261214T201819Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:973924bf4006032e4733cde26920dea2200375bd2efb989180b4ac889a790996
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:70da765b93e01e845ad56988d4a1e3891b344727d7420c5184b7a3122b86610e (d3761558bc57ac492d7717f8ba82b1bd8e1bebd5), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T20:35:10Z; live verification pending.

## Verified completion

At 2026-12-14T20:37:41Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:973924bf4006032e4733cde26920dea2200375bd2efb989180b4ac889a790996, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T20:37:59Z three consecutive uncached checks confirmed the exact backend and storefront identities.
