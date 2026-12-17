# One-off release: Ops health: failing worker order reads count as stalled

Mage reads failed 35 min on 17 Dec while engine heartbeats looked healthy

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source d7dca8df4ae80182874e2b3a1665f1ec1eed345d (archive SHA-256 9f599eecbc8b574be5a61cd4b56b2879faaa0c2e47890ced311b710c481ea7c7); commits since the live backend:

- d7dca8df ops health: home-worker order reads failing in a row count as stalled

## Exact-source validation

Home VM validation passed from 2026-12-17T19:59:04Z to 2026-12-17T20:11:39Z (13 min) with check plan proof=true, browser=functional. Phases: install 53s, source 238s, proof-standard-a 387s, backend-scripts 402s, proof-standard-b 412s, proof-recovery 449s, local-stack 462s, proof-inventory 1s. Backend units: 5744 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T195825Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:8864b79916ba3b055f8d489162ae28d337c4a6f6300a749dd8b03ec178bc220b
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ed99968ce058e119803025c34431ce3709056c63a5d364ad65216ada9846bab1 (dab1a4ebfd445cdc64fae58e1f2920537e4a99ce), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35 (f28b14482fa579d6207f0d3f8489792e833dca11). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T20:13:49Z; live verification pending.

## Verified completion

At 2026-12-17T20:16:00Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:8864b79916ba3b055f8d489162ae28d337c4a6f6300a749dd8b03ec178bc220b, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T20:16:38Z three consecutive uncached checks confirmed the exact backend and storefront identities.
