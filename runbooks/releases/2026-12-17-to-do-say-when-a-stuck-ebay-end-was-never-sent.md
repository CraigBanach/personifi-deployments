# One-off release: To-do: say when a stuck eBay end was never sent

The 16 Dec stuck end never reached eBay; the To-do did not say so

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source f02cb6341599f791d79b0e99b30591ad68a93345 (archive SHA-256 4ddb9a23db9d0787201d69fb467e458fc3a9855d5b9571575504a9e09b880de4); commits since the live backend:

- f02cb634 To-do: say when a stuck eBay end was never sent to eBay

## Exact-source validation

Home VM validation passed from 2026-12-17T10:19:06Z to 2026-12-17T10:36:03Z (17 min) with check plan proof=true, browser=functional. Phases: install 60s, source 415s, proof-standard-a 450s, backend-scripts 472s, proof-standard-b 489s, proof-recovery 526s, local-stack 542s, proof-inventory 0s. Backend units: 5734 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T101820Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:3262bed5f2c23e01180e18beef3ddd0461711dd8ced856779459e8f9d3c2e2c4
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:0215c366914df5d0fa36692685d51ba410cb6bdca71c648f92d586750e574c11 (cd50ec4ed824d6169b7c17ab2e9450a723d6012a), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T10:37:51Z; live verification pending.

## Verified completion

At 2026-12-17T10:40:04Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3262bed5f2c23e01180e18beef3ddd0461711dd8ced856779459e8f9d3c2e2c4, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T10:40:40Z three consecutive uncached checks confirmed the exact backend and storefront identities.
