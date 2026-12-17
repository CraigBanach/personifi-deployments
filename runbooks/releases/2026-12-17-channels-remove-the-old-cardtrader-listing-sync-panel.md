# One-off release: Channels: remove the old CardTrader listing sync panel

The old sync is gone; its panel read as stalled and its Sync now button did nothing

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 2c954a38c6d66c00224890894dc8d552aeb68d2a (archive SHA-256 0f6a331dab1b9ccf2e345bb3ca971c3e6574311577b0d50d60f16fbf57d145e5); commits since the live backend:

- 2c954a38 Channels → CardTrader: remove the old listing sync panel

## Exact-source validation

Home VM validation passed from 2026-12-17T07:41:33Z to 2026-12-17T07:59:07Z (18 min) with check plan proof=true, browser=functional. Phases: install 53s, source 361s, proof-standard-a 546s, backend-scripts 564s, proof-standard-b 582s, proof-recovery 613s, local-stack 639s, proof-inventory 0s. Backend units: 5743 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 608 passed exactly once (241 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T074050Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:a602f38ec6263fd394391e7eb5f7b548c23ebd06d41e4af887522caf41c282d9
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1eb07fb9fab8bfc93a81fc2043af59267fedab22ed21f38ffc30ba88dcf4a64a (82ebf982583830aa021decc89eabe77afdf8b1cb), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T08:01:17Z; live verification pending.

## Verified completion

At 2026-12-17T08:03:49Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:a602f38ec6263fd394391e7eb5f7b548c23ebd06d41e4af887522caf41c282d9, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T08:04:05Z three consecutive uncached checks confirmed the exact backend and storefront identities.
