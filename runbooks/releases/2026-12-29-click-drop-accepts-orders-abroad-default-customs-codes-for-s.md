# One-off release: Click & Drop accepts orders abroad; default customs codes for single cards

CardNexus #447 (Switzerland) and Cardmarket #434 (France) were refused by Click & Drop. Orders abroad now go over with customs lines, as drafts where no service is mapped, and single cards use the saved HS code and origin. Also ships b845f64a, already on main.

Owner approval: "Get it live". Exact main source ff73d7ffdceb3a76169f3849b97e980b1c72c0b8 (archive SHA-256 56202ca39d5da6599f7936d41b677fa0eab04040b3e3b28d0d25ea286284ce60); commits since the live backend:

- ff73d7ff feat(click-and-drop): send orders abroad, and fill in customs codes for single cards
- b845f64a fix(orders): clear a missing-product note whose card name holds a full stop

## Exact-source validation

Home VM validation passed from 2026-12-29T20:03:38Z to 2026-12-29T20:16:54Z (13 min) with check plan proof=true, browser=functional. Phases: install 55s, source 255s, proof-standard-a 386s, proof-recovery 406s, proof-standard-b 421s, backend-scripts 428s, local-stack 485s, proof-inventory 0s. Backend units: 5768 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261229T200256Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:2ec0459fa42b879e2ed2969b9ef778b3e0b182985189ac2d789b689c8445bb93
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3a3977c749d05c65dd10fa470b1a4006172d89d77bbe900c79ec4dcdc1249f7d (235ad88a69f6d7bd6030cba58ca9d87fa69ca4d6), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (cc3ec72a0b652fd12c979038f6caa2df9e0a8c6e). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-29T20:19:20Z; live verification pending.

## Verified completion

At 2026-12-29T20:21:14Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:2ec0459fa42b879e2ed2969b9ef778b3e0b182985189ac2d789b689c8445bb93, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-29T20:21:38Z three consecutive uncached checks confirmed the exact backend and storefront identities.
