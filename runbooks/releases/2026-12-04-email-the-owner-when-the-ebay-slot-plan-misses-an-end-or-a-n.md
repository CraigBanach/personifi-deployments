# One-off release: Email the owner when the eBay slot plan misses an end or a new listing is refused

Hourly read-only check emails once per London day per kind: a planned end that renewed anyway, or a planned new listing the publisher refused, listing each product. New Channels alert email setting EBAY_ALERT_TO_EMAIL (falls back to the Cardmarket alert mailbox); one migration widens the alert-name check.

Owner approval: "Yes (release alerts straight after); continue". Exact main source 8892da6031f4b2312d66affb388c1217006c11f0 (archive SHA-256 bac7d60ab19d14982366d2169c4d1d1904f38dcc061a90464a68b90e40f907a5); commits since the live backend:

- 8892da60 feat: email the owner when the eBay slot plan misses an end or a new listing is refused

## Exact-source validation

Home VM validation passed from 2026-12-04T10:46:21Z to 2026-12-04T11:09:46Z (23 min) with check plan proof=true, browser=functional. Phases: install 48s, source 305s, local-stack 400s, backend-scripts 261s, proof-standard-a 259s, proof-standard-b 243s, proof-recovery 285s, proof-inventory 0s. Backend units: 5151 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261204T104539Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:53c672fb1bb3491c61ee6b9fd8455de130da23968edcd287d74690a10c834daf
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c91b29e1725761a1712f3ad0a33452b021ecbe2e7902afc66ebccbf554e57fae (6741abfffed16aff9d66cfdbc24257d6b0b1fd47), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54 (e584628a58a2f5c82428eeb0feae27507c5fe0b2). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261204103000EbayAlertEmailSetting.ts): automatic rollback is disabled.

## Managed rollout

Deployed on the Hostinger box through Coolify (tcg-store infra/coolify/deploy-release.sh): Medusa worker stopped, migrations run once from the new image, then rolling updates of web and storefront (the old container serves until the new one is healthy) and a worker redeploy. Worker drain acknowledged zero active jobs before submission. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-04T11:16:48Z; live verification pending.

## Verified completion

At 2026-12-04T11:18:19Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-12-04T11:18:21Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: 91b623ddd57e690977f96587751611699ad1eb3d.
