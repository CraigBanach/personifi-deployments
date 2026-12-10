# One-off release: Shop settings holds keys, switches and alert emails; order-switch To-do points to Status

Phase 6: settings panels move off Channels → Overview; To-do link fix

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 7c6384b4c58b1130c501ea8a8ba4caa1a929c4e3 (archive SHA-256 f971224c6797e644611d27b5762906e6cf2dc304aff1deef003f35978a0f9027); commits since the live backend:

- 7c6384b4 feat: marketplace keys and sync switches move to Shop settings
- 5faf1608 fix: order-switch-ready To-do points to the Status tab's stock engine panel
- 08907a63 feat: alert emails and review invitation BCC move to Shop settings
- fd54db93 docs: phase 6 inventory maps each Channels panel to its To-do source

## Exact-source validation

Home VM validation passed from 2026-12-10T06:50:31Z to 2026-12-10T07:16:39Z (26 min) with check plan proof=true, browser=functional. Phases: install 50s, source 392s, local-stack 493s, backend-scripts 283s, proof-standard-a 272s, proof-standard-b 260s, proof-recovery 306s, proof-inventory 0s. Backend units: 5325 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261210T064951Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:b341675e03ad65e82da188c467ecf2a102890dbc7ccca5534e8025404e300648
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b789d68e25d7ee4ada1f6f24969e4a8608f0728332ab3c70e8cc283754718a0f (cd4918987be64ad0dae6070f847ea4f0f81ed3d3), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-10T07:21:08Z; live verification pending.

## Verified completion

At 2026-12-10T07:24:06Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b341675e03ad65e82da188c467ecf2a102890dbc7ccca5534e8025404e300648, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-10T07:24:26Z three consecutive uncached checks confirmed the exact backend and storefront identities.
