# Weekly upstream synchronization — 2026-12-15

Authority: `docs/superpowers/specs/2026-08-30-weekly-upstream-sync-design.md` and the scheduled task. Conflicts and failing verification are work to resolve, not stopping conditions. Never use ADB, install, or launch an APK.

## Input window

- Fork master: `f2eaa7538ffe46bbe10ae0fc47502ac5ee9edd99`.
- Upstream main: `3908a0be04413a11d2834aaca9066ad05aadbfb5`.
- Exact divergence: 57 fork-only / 187 upstream-only commits. Exact commit sets are `upstream/main..origin/master` and `origin/master..upstream/main` at these pinned heads.
- Checkout: `D:/Temp/feed-flow-weekly-sync-2026-12-15`, branch `sync/upstream-2026-12-15`. D: exception is required for build/dependency small-file I/O. Disposable orchestration and verification files: `E:/Temp/feed-flow-weekly-sync-2026-12-15`.

## Stages and acceptance mapping

| Stage | Status | Acceptance |
| --- | --- | --- |
| source-integration | COMPLETE | Merge without rebase/force; adopt upstream architecture; preserve all ten contracts below; resolve catalog IDs without discarding either side; retain meaningful fork tests and private signing workflow. |
| integrated-validation | COMPLETE | Translation refresh, focused widget/settings/desktop activation checks, then `detekt allTests :androidApp:assembleFDroidRelease`, all through managed gates with the required resource profile and verified process exit. Inspect real reports and resolve failures. |
| signed-delivery | ACTIVE | Refresh refs; non-force master push; next unused version-aligned tag; established private signing workflow succeeds; independently retrieve APK/checksum and previous release, verify identity/version/source/signature continuity; read back publication and clean task-owned expendable state. |

## Required contracts

1. Configurable Card surfaces.
2. Background color/opacity including full transparency.
3. Radius, separation, divider inset/opacity and accurate preview.
4. Inset dividers over the launcher's external glass background.
5. Fill-row/cropped images with bounded bitmap/serialized payload.
6. Exact launcher sizing and resize stability.
7. Freshness, image safety and payload limits.
8. Persisted per-widget settings and preview parity.
9. Meaningful fork unit/UI tests and E2E source coverage, adapted rather than discarded.
10. Permanent signing identity and existing GitHub Actions secret contracts.

## Integration findings

Only the Markdown/HTML Maestro catalogs conflict: upstream introduced REG-191 through REG-193. Preserve those and renumber the unchanged fork widget journey to REG-194, updating both catalogs and guide. Android widget implementation and fork signing workflow have no changes relative to the previous fork head. Upstream removes a redundant iOS date-settings round-trip test; it is unrelated to Android fork contracts and remaining iOS settings tests are retained.

Source reconciliation passed: 92 protected widget/settings/activation/signing files audited; only upstream's unrelated iOS duplicate-test removal differs. Both catalog conflicts are resolved and the unchanged widget journey is REG-194. All ten source contracts remain present; correctness remains unverified pending required gates. No new abstractions, owners, obsolete paths, stacked workarounds or consolidation debt introduced.

Translation audit: 32 changed locale XML files have no duplicate or extra English keys; untranslated keys retain English fallback and no translation completion is claimed. No store copy, generated listing, screenshot copy or screenshot assets changed. Live store checks unavailable: gplay, asc and pcenter are not installed; no live drift, upload or screenshot-generation claim. The upstream author's Obsidian Base is not this fork's delivery surface.

Blockers: required verification is pending acceptance work within the active stage, not an external impediment. Tracked deferrals: none. Store publishing, screenshots, device/Maestro execution, and iOS execution are outside this Windows Android fork synchronization; no coverage claim is made for them. Local signing uses only an ignored disposable validation key; the permanent private key stays in Actions.

## Prepublication verification and final source reconciliation

Original readiness receipt `aaf9d86342e5abe15edcdfbaa97bab1c` passed original attempts 1–3: translation `eb574bdec38809965d8ad2df93ca7604`, focused `3e427979c90aed7897d66638c15cc7ae`, full `ae06b0579d9014591917f7d04ad3fb21`. Native tree exit, Gradle exit 0, required profile/fail-fast policy and post-build daemon exit verified for each. Actual test XML has no failures/errors or Android/widget/Desktop skips; only three shared native-iCloud macOS assumptions. Detekt XML has no findings; the documented flattened KMP and IntelliJ tooling diagnostics did not fail tasks. Required widget/settings/activation reports and exactly one local F-Droid release APK were inspected. The report checker was corrected to recognize the two actual native-iCloud assumption messages; no application, test gate or skip policy was changed.

All ten specification contracts reconcile to retained implementation, meaningful regression source and passing required gates. No remaining source gaps, integration blockers, tracked deferrals or design-debt consolidation required. Translation refresh did not change tracked source. Weekly automation read back ACTIVE for this exact chat. Candidate release is `1.22.0-widget-card.4`, subject to fresh refs and unused-tag checks; permanent certificate continuity target is `f6d929b0e4e6aa7f147e6acd941050a9ac433fc45030687003b6e2e2859248fd`. Public release/task receipt will close signed-delivery only after independent verification and cleanup; no docs-only extra application release.
