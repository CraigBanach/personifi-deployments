# One-off release: Set listing pictures: ex mark and better cards

The real ex mark, the Scarlet & Violet logo, and no blank, land or repeated cards on choose-your-card main pictures

Owner approval: "Owner in chat, 30 Dec 2026: 'For this, use the stylised EX, in fact, audit every set listing for the banner image to be good.'; standing instruction for this session to orchestrate releases". Exact main source 8564e041d33817fd3c53c68fbeae8cd9249a5a1f (archive SHA-256 83b2ef7652625bf8ba907852a60afc5b521ed73505ff66cb6b9d1ba59025adfd); commits since the live backend:

- 8564e041 feat(ebay): the ex mark, and livelier cards on every set picture

## Exact-source validation

Home VM validation passed from 2026-12-30T19:45:12Z to 2026-12-30T19:58:47Z (14 min) with check plan proof=true, browser=functional. Phases: install 60s, source 259s, proof-standard-a 388s, proof-recovery 408s, proof-standard-b 420s, backend-scripts 435s, local-stack 495s, proof-inventory 0s. Backend units: 5935 passed, 0 failed. Browser results: stateful 42, readonly 53, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261230T194429Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:91f6c729f213fb7e8a889c01928c7152a40336d42efb9336cd6c0cda6f7060f7
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e48421b238e775f205561b2bcc27dabe9df118402247e7b37e0c09cb4d2bc83b (e9b5ef6f1fceae0cc760814232975f6b02e05c48), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8 (e9b5ef6f1fceae0cc760814232975f6b02e05c48). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261230222000EbayPokemonLogos.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-30T20:42:30Z; live verification pending.

## Verified completion

At 2026-12-30T20:44:55Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:91f6c729f213fb7e8a889c01928c7152a40336d42efb9336cd6c0cda6f7060f7, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-30T20:45:18Z three consecutive uncached checks confirmed the exact backend and storefront identities.
