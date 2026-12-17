# One-off release: To-do: keep an unlisted List now request while the product has stock

11 Dec Marvel Jumpstart request would drop off To-do on 18 Dec unresolved

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 0bc874073eb2e3ea536c0db7920c164813dffaa1 (archive SHA-256 8d5876903c0339c741c97ef13bbb95b1572f229b5753e7e9722103ba57365041); commits since the live backend:

- 0bc87407 To-do: keep an unlisted List now request while the product has stock

## Exact-source validation

Home VM validation passed from 2026-12-17T15:27:03Z to 2026-12-17T15:39:51Z (13 min) with check plan proof=true, browser=functional. Phases: install 61s, source 242s, proof-standard-a 384s, backend-scripts 406s, proof-standard-b 416s, proof-recovery 448s, local-stack 463s, proof-inventory 0s. Backend units: 5739 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T152624Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c06fa46afe356d745be30453dc040b1dd1698d62f0c4aa9ab2ebf081e0068066
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1d06f87cf81b5517a56abf843cb5bac52fadc9f2630bc557c09246f970ca1e2e (2d47bc683e5935e9abad54cfbdb2914a448c064f), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T15:42:59Z; live verification pending.

## Verified completion

At 2026-12-17T15:45:40Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c06fa46afe356d745be30453dc040b1dd1698d62f0c4aa9ab2ebf081e0068066, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T15:46:18Z three consecutive uncached checks confirmed the exact backend and storefront identities.
