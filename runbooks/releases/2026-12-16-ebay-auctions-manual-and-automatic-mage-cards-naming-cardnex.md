# One-off release: eBay auctions (manual and automatic), Mage Cards naming, CardNexus photo and Cardmarket copy fixes, release and watchdog visibility

Peer fixes 4dcf2f28 + 71998225, Mage commits, eBay auctions incl. automatic auctions ON (owner said release it ON in this session, 16 Dec), and ops-health release and Cardmarket pause reporting.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source f85bf7bbe57907d1e493d5fe7fdecabdbab6ca1f (archive SHA-256 15dacdd1e956201fed2569237e7b631dc30d80ffc247d2793003855c74f4addc); commits since the live backend:

- f85bf7bb feat(ops-health): report a Cardmarket worker paused over 20 minutes
- cef69c5a feat(ebay): auctions start by themselves every evening
- 570f40e7 revert: no Add all singles button on Mage Cards (owner wants a one-off)
- d89bc673 feat(mage): add every published single to the channel Mage Cards sells from
- 519e0444 feat(mage): call the channel Mage Cards everywhere in the admin
- 0d2ad94d docs: phase 6 branch heads after the 16 Dec rebases
- 296136e9 feat(ebay): sell single cards through the Shop's free auctions
- 297d7dab feat(ops-health): report a failed release and watchdog restarts
- 3bc5fc1e feat(release): watchdog restarts show on To-do
- 71998225 fix(cardmarket): offer scanned copies one at a time, so each article can show its picture
- 4dcf2f28 fix(cardnexus): photo uploads no longer read as failed and repeat; newest held cards first
- 354024ec fix(release): the watchdog restarts a hung backend worker

## Exact-source validation

Home VM validation passed from 2026-12-16T23:36:35Z to 2026-12-16T23:52:33Z (16 min) with check plan proof=true, browser=full. Phases: install 49s, source 262s, backend-scripts 464s, proof-standard-a 490s, proof-standard-b 518s, proof-recovery 540s, local-stack 646s, proof-inventory 0s. Backend units: 5733 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261216T233553Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:6ed151638ebe52f2d729c176c70f1c242506391f512ada6d585aa7b42549a451
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:8fe1898f723142a5c78236a1523397a27d21873d3d0dc94d00c6e9c5c5c9d39c (c3edb0a4120fd5044abd4aa121eddb34d97d5266), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261216235500EbayAuctions.ts, apps/backend/src/modules/channel-sync/migrations/Migration20261217000500EbayAuctionsAuto.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T23:54:24Z; live verification pending.

## Verified completion

At 2026-12-16T23:56:35Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6ed151638ebe52f2d729c176c70f1c242506391f512ada6d585aa7b42549a451, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T23:57:15Z three consecutive uncached checks confirmed the exact backend and storefront identities.
