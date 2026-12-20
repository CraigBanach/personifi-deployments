# One-off release: CardTrader draft note names the buyer's postage

#382 paid tracked; draft note was generic

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 17f3b8afb4204f01c0e874820ba33fd9582a6efd (archive SHA-256 4e4e8942261a7f89bdb3992256bb4b2612033404759905ce19947109ea6a2fea); commits since the live backend:

- 17f3b8af fix(click-and-drop): CardTrader draft note names the buyer's postage
- 7236dfad test(storefront): wait for hydration before expecting the Add button enabled

## Exact-source validation

Home VM validation passed from 2026-12-20T03:08:49Z to 2026-12-20T03:23:08Z (14 min) with check plan proof=true, browser=full. Phases: install 53s, source 239s, proof-standard-a 405s, backend-scripts 420s, proof-recovery 424s, proof-standard-b 442s, local-stack 565s, proof-inventory 0s. Backend units: 5662 passed, 0 failed. Browser results: stateful 39, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 579 passed exactly once (232 standard-a, 194 standard-b, 153 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261220T030808Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:e4d092482ad1c47bf06baa0a6ce2f72fcae35c6267f3afa641661968af31062b
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6dc50e38f35f0db1e0df46c91bc7780ae84db66089586c374f7db62223082352 (6943d16688f79a5548c8fd4566434605cafd5c1a), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-20T03:25:17Z; live verification pending.

## Verified completion

At 2026-12-20T03:27:32Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:e4d092482ad1c47bf06baa0a6ce2f72fcae35c6267f3afa641661968af31062b, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-20T03:28:05Z three consecutive uncached checks confirmed the exact backend and storefront identities.
