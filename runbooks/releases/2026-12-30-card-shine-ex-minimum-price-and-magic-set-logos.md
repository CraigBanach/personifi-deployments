# One-off release: Card shine, ex minimum price and Magic set logos

Holo and reverse holo shine on the right part of the card, ex cards from 1.25 in choose-your-card listings, official Magic set logos on the main pictures

Owner approval: "Owner in chat, 30 Dec 2026: 'Make the holo more evidient. Reverse holo is fine. Full art, EX don't need a foiling shine. Magic should keep the old foiling.'; 'For the holofoils, can you make the border shine/sparkle as well? Yes to the pricing recommendation'; 'The Set Symbols are stylised rather than the actual source logos, can you fix that?'; standing instruction for this session to orchestrate releases". Exact main source e9b5ef6f1fceae0cc760814232975f6b02e05c48 (archive SHA-256 6d9a7ed3d48c6f3febe21906715470a97d5994e60490c87aa5bf609236aefc04); commits since the live backend:

- e9b5ef6f feat(ebay): the official set logos on Magic listings
- dc725245 test(cards): the holo border shines too
- 5dfd17de feat(ebay): set symbols on Magic listings, 1.25 minimum for ex cards, holo borders shine
- dc039d35 feat(cards): holo and reverse holo cards shine only where the printed card does

## Exact-source validation

Home VM validation passed from 2026-12-30T19:02:23Z to 2026-12-30T19:17:48Z (15 min) with check plan proof=true, browser=full. Phases: install 63s, source 259s, proof-standard-a 400s, proof-recovery 430s, proof-standard-b 438s, backend-scripts 441s, local-stack 603s, proof-inventory 0s. Backend units: 5931 passed, 0 failed. Browser results: stateful 42, readonly 112, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261230T190143Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:e48421b238e775f205561b2bcc27dabe9df118402247e7b37e0c09cb4d2bc83b
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:82fe6721070075751f1debcf22a9d65037e7f92addca564667b31e0916d3d8e9 (4c6c2f0b8c6ce473537803c62feec9b7563d1ef1), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:ceb42709fa9956021bf55ea1c3591e712c97da4e71b624a2ea965a1636b0c1cd (bd0a0daf736241be1d07296acff606ec674d2c17). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261230220000EbayCardShine.ts, apps/backend/src/modules/channel-sync/migrations/Migration20261230221000EbayMagicSetLogos.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-30T19:23:18Z; live verification pending.

## Verified completion

At 2026-12-30T19:26:40Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e48421b238e775f205561b2bcc27dabe9df118402247e7b37e0c09cb4d2bc83b, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:49f3409f72d216e2277e272dc0851864b378ece0a0877701cd57e69a870752a8, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-30T19:27:08Z three consecutive uncached checks confirmed the exact backend and storefront identities.
