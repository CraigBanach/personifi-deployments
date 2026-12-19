# One-off release: Unlinked eBay sale Lower stock also lowers the bin

Each use left the bins high and made a shelf difference

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 98e1af89c0c7f0e06fd736a63bfc80585262905c (archive SHA-256 5dccf07337643115b442396f22b9f7f070e0a2c9d3c9945ee611c42220e86035); commits since the live backend:

- 98e1af89 To-do: name marketplace lines marked missing as a shelf-difference cause
- c43c301d Unlinked eBay sale: Lower stock also lowers the bin the packs left

## Exact-source validation

Home VM validation passed from 2026-12-19T18:04:17Z to 2026-12-19T18:18:52Z (15 min) with check plan proof=true, browser=functional. Phases: install 52s, source 278s, proof-standard-a 452s, backend-scripts 462s, proof-standard-b 488s, proof-recovery 526s, local-stack 544s, proof-inventory 0s. Backend units: 5781 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T180335Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:b34f39098abd8360919379843338418658cdaadd12dea58db3bd943a3a6d3718
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:835759f937069fd4f792c452182a987d5c8aa32ee90487b7e08316b888328483 (e682adcebddb425a9091c7d8c4a91b45c808e485), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T18:20:45Z; live verification pending.

## Verified completion

At 2026-12-19T18:22:41Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b34f39098abd8360919379843338418658cdaadd12dea58db3bd943a3a6d3718, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T18:23:04Z three consecutive uncached checks confirmed the exact backend and storefront identities.
