# One-off release: eBay feedback never blocks pages, checkout opens the needed step, review-invitation BCC

The homepage no longer waits on eBay for the feedback block (served from cache, hidden if eBay is slow). Opening /checkout without a step now opens the step the basket needs, so a basket with only a delivery-estimate country no longer shows the address as done. Adds the optional review-invitation BCC on website shipment emails (two additive migrations; inert until an address is set).

Owner approval: "release them; include 5fc97115: yies". Exact main source e584628a58a2f5c82428eeb0feae27507c5fe0b2 (archive SHA-256 2ee40f05fc82e2550498880d1055ef3ee9d52814b0bd7571feb361d16e442a37); commits since the live backend:

- e584628a test: eBay feedback route tests follow the never-wait cache
- 5fc97115 feat: BCC a review invitation address on website shipment emails
- b0ca3498 fix: /checkout without a step opens the step the basket needs
- ba075c2f fix: pages never wait on eBay for the feedback block

## Exact-source validation

Home VM validation passed from 2026-12-02T22:53:34Z to 2026-12-02T23:17:24Z (24 min) with check plan proof=true, browser=full. Phases: install 49s, source 327s, local-stack 502s, backend-scripts 264s, proof-standard-a 258s, proof-standard-b 244s, proof-recovery 286s, proof-inventory 0s. Backend units: 5121 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261202T225252Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:0a461016e8353c147d216cfd1ede59e9e3a4d5c872262326b1c75fe7b04a8954
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:c7f20b6751c6ee139b7ea64538288c7dad194f2a0356ef94bbd55252cc50bf54

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:29cc27661af8d60782b8bb4f1c936fba4589d80509493e1ee6936f10d0a11fbc (1c3f195e60b587cd939c7efa6fec678769b439ec), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:2d5c412e5242bc2b9facc47b2d220133a3435639dd9460493beff7b167a6007a (847b1c01ebf23314df45eb868bb58509b1ba0752). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261202160000ReviewInvitationBccSetting.ts, apps/backend/src/modules/email-audit/migrations/Migration20261202160500SmtpExtraBcc.ts): automatic rollback is disabled.

## Managed rollout

Worker drain acknowledged zero active jobs before submission. Every non-release manifest field is preserved; config/catalog execution stay false. Completion requires three consecutive exact-identity readiness checks and a production checkout smoke check (cart, delivery options, Stripe offered, checkout page renders; no payment is created) before the worker resumes.

Submitted 2026-12-02T23:18:10Z; live verification pending.

## Verified completion

At 2026-12-02T23:24:56Z, three consecutive uncached checks confirmed the exact backend and storefront identities, API health and /gb. At 2026-12-02T23:25:08Z the checkout smoke check passed: basket add, GB delivery options, Stripe offered and /gb/checkout rendering the item (test basket emptied; no payment created). The worker drain was resumed with zero active jobs.

GitOps promotion commit: a4dffb86861565930199bcc26e74e4d79b33397f.
