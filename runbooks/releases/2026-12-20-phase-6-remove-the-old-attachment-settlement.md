# One-off release: phase 6: remove the old attachment settlement

Last phase 6 removal; attached orders settle on the new core

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 6943d16688f79a5548c8fd4566434605cafd5c1a (archive SHA-256 feb911c3899dc26ca33edbc570ac40b8c1398204fdd488115988261cf383118f); commits since the live backend:

- 6943d166 Merge commit '6577ec908607d320833579691dd93dcb342f7feb' into phase6-attachment-settlement
- 9b21cd98 Merge remote-tracking branch 'origin/main' into phase6-attachment-settlement
- d8e76b1b Merge commit 'b271f6c765dcfd7136847c10aba6a56b49f80175' into phase6-attachment-settlement
- bbeb4fae To-do coverage test: 43 sources after merging main
- 8bb6ff30 Merge remote-tracking branch 'origin/main' into phase6-attachment-settlement
- f6223b72 Merge commit 'c23583cf2e4156638a296f8921f45e43953b93b5' into phase6-attachment-settlement
- 09ca7bb2 Merge branch 'main' into phase6-attachment-settlement
- 7148697f Merge remote-tracking branch 'origin/main' into phase6-attachment-settlement
- 95773018 phase 6: proof drops the Zero dispatched-reconciliation scenario
- a37535b4 phase 6: remove the attachment maintenance scripts
- 65b7265f phase 6: attachment adapters keep only their pick authorities
- cc97844a phase 6: attachment settlement keeps only its committed-settlement reader
- 088f9c16 phase 6: remove the reconcile-dispatched-attachment script
- 0ff41269 phase 6: Click & Drop no longer ships old attached CardTrader orders
- 57de41d9 phase 6: remove the attachment settlement sweep
- 1bb189fe phase 6: remove the manual eBay held-order recovery
- 7dfb8489 phase 6: proof drops the eBay attached-order pick scenario
- 2f29bc77 phase 6: remove the old attached-order settlement panel, routes and job
- 329d31c9 phase 6: dispatch guidance reads old attached orders from their records
- 642bd028 stack: CardTrader orders removal proof fix (b4338dce)
- b4338dce phase 6: drop the emptied CardTrader discovery block from the proof
- 33760734 phase 6: pick run drops the old Zero batch missing-card dropdown
- be7127d3 phase 6: order-page pick refuses old attached orders
- 126e5773 phase 6: pick-run confirm tests follow the attached-path removal
- 0baea640 phase 6: pick-run confirm drops the old attached-order path
- 9209387f stack: CardTrader orders removal (for the attachment-settlement removal)
- aff799ca refactor: drop To-do's old CardNexus order intake check
- 49d639c9 refactor: remove the old CardNexus order flow and stock sync (redesign phase 6)
- e6f5c7e0 phase 6: remove the old CardTrader order intake (merge after the orders switch)

## Exact-source validation

Home VM validation passed from 2026-12-20T01:55:49Z to 2026-12-20T02:10:02Z (14 min) with check plan proof=true, browser=full. Phases: install 50s, source 236s, proof-standard-a 406s, proof-recovery 426s, backend-scripts 427s, proof-standard-b 443s, local-stack 565s, proof-inventory 0s. Backend units: 5661 passed, 0 failed. Browser results: stateful 39, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 579 passed exactly once (232 standard-a, 194 standard-b, 153 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261220T015510Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:6dc50e38f35f0db1e0df46c91bc7780ae84db66089586c374f7db62223082352
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:501f7ff702824c22574056bd9ffeb8a555a58e715de8813de91287779bab6414 (6577ec908607d320833579691dd93dcb342f7feb), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-20T02:16:31Z; live verification pending.

## Verified completion

At 2026-12-20T02:18:26Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6dc50e38f35f0db1e0df46c91bc7780ae84db66089586c374f7db62223082352, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-20T02:18:49Z three consecutive uncached checks confirmed the exact backend and storefront identities.
