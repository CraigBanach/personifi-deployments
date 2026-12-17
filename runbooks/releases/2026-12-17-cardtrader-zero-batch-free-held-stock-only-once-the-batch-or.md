# One-off release: CardTrader Zero batch: free held stock only once the batch order exists

A failed batch attempt left sold cards back on sale; first new-core batch due Sun 20 Dec

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source cd50ec4ed824d6169b7c17ab2e9450a723d6012a (archive SHA-256 f17471c086131a7055c89fe78ad4091e5468fc2671ce647d7dd68114107e520f); commits since the live backend:

- cd50ec4e CardTrader Zero batch: free held stock only once the batch order exists

## Exact-source validation

Home VM validation passed from 2026-12-17T09:59:31Z to 2026-12-17T10:13:55Z (14 min) with check plan proof=true, browser=functional. Phases: install 51s, source 276s, proof-standard-a 450s, backend-scripts 458s, proof-standard-b 482s, proof-recovery 519s, local-stack 536s, proof-inventory 0s. Backend units: 5732 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T095851Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:0215c366914df5d0fa36692685d51ba410cb6bdca71c648f92d586750e574c11
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e158c28e0e1d5f4936a64c523cab4ea655179fd6431156e1502970895519bbd7 (cf8a2611aa94065d842ff61847f3b7cb38004a62), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T10:15:46Z; live verification pending.

## Verified completion

At 2026-12-17T10:17:33Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:0215c366914df5d0fa36692685d51ba410cb6bdca71c648f92d586750e574c11, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T10:18:04Z three consecutive uncached checks confirmed the exact backend and storefront identities.
