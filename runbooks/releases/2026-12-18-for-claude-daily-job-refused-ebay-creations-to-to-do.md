# One-off release: For Claude daily job; refused eBay creations to To-do

Owner 17 Dec: email only urgent; daily Claude lane

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 5d2c929eff36a2bd1ac62595ade224226239cb60 (archive SHA-256 157fb86c5f89e985a891e48940d6095742f87d00318d38bc1f042f9debc180d4); commits since the live backend:

- 5d2c929e Actions → For Claude: show what Claude decided on each item
- 6275b427 docs: alert lanes (email, To-do, For Claude) and the daily run
- 0b3c8d40 To-do coverage test: 43 sources with eBay refused creations
- 7e4662c6 Actions: read Claude's last run only on the For Claude tab
- 56fb90c1 eBay refused creations: a To-do item, not an email
- 0b119ec6 For Claude lane: daily home-server run reads the lane and reports back

## Exact-source validation

Home VM validation passed from 2026-12-18T12:21:31Z to 2026-12-18T12:36:01Z (15 min) with check plan proof=true, browser=functional. Phases: install 51s, source 270s, proof-standard-a 463s, backend-scripts 477s, proof-standard-b 484s, proof-recovery 525s, local-stack 548s, proof-inventory 0s. Backend units: 5699 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261218T122046Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:67d67523e844bf67afd142099b2e76460e5aa35a392d3adf2c197dd56042dedc
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:d3a557b254f38ab6768a05965d4b9b14551503b43c5159bcf92501650c024171 (d6a59227ec3d56b35c88eb859f3db20197b03108), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (4bd323fa9b34398b2e4735343d8bfeb8a68e4560). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261218120000ClaudeLaneRun.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-18T12:37:58Z; live verification pending.

## Verified completion

At 2026-12-18T12:40:12Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:67d67523e844bf67afd142099b2e76460e5aa35a392d3adf2c197dd56042dedc, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-18T12:40:47Z three consecutive uncached checks confirmed the exact backend and storefront identities.
