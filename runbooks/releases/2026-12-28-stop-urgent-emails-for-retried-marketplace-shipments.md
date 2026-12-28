# One-off release: Stop urgent emails for retried marketplace shipments

eBay order #433 was emailed as urgent with [object Object] although the shipment was retried and recorded by itself. The real error text is now kept and logged, and a posted parcel being retried goes to the For Claude lane instead of the owner's email.

Owner approval: "Yes (owner, 28 Dec 2026, asked: run that release of bd5125df to the live shop?)". Exact main source bd5125df72242f4d81ffd4c7a3acd73d4e918874 (archive SHA-256 734972f6bde952c80e7b6c8a53bd4ff93d2e5aa728bceb95a447f28b738f29b5); commits since the live backend:

- bd5125df fix(alerts): never email a shipment that is retried on the next read; keep the real error

## Exact-source validation

Home VM validation passed from 2026-12-28T16:34:56Z to 2026-12-28T16:48:24Z (13 min) with check plan proof=true, browser=functional. Phases: install 53s, source 250s, proof-standard-a 411s, proof-recovery 428s, backend-scripts 442s, proof-standard-b 450s, local-stack 504s, proof-inventory 0s. Backend units: 5745 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261228T163413Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:4efb7b8975231fef3b094f404a8c53640e540a207c0db9ac3ecdbb9aa938c883
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c18e557092f25f7b7b357ff7cfcdb9860ede13ea1ed21294cef3da2875873be0 (49ab89ab8b9eadabe9c2636fccfe113df5eabe08), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (cc3ec72a0b652fd12c979038f6caa2df9e0a8c6e). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-28T16:50:29Z; live verification pending.

## Verified completion

At 2026-12-28T16:52:54Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:4efb7b8975231fef3b094f404a8c53640e540a207c0db9ac3ecdbb9aa938c883, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-28T16:53:18Z three consecutive uncached checks confirmed the exact backend and storefront identities.
