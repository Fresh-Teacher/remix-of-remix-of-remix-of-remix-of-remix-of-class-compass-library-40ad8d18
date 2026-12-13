# Repository app import

## Remaining Beta batch integration
- [x] Audit TutorView, ExoticNotes, Teacher.ac, and Mukalele; verify all 38 existing overlays match deterministic generation and save reports.
- [x] Test URL scope, conservative classification, repeatability, discovery, search, and source preservation (40 TypeScript provider tests and 41 Python tests passed; one historical-audit check skipped).
- [x] Verify all four providers through live shelves, search, and document navigation, including original URLs and visible download controls.
- [ ] Complete live global-search pagination verification when the search catalog fetch succeeds; the Primary Seven check returned “Library search is unavailable” with a fetch error. Automated pagination tests passed.
- [x] Keep New Documents (Beta) unchanged, as requested.

## Asbat integration
- [x] Audit Asbat links and emit separate overlays with validated curriculum destinations.
- [x] Test conservative placement, source preservation, discovery, deduplication, and viewer handling.
- [x] Verify representative Asbat shelves, search, and detail navigation in the running app.

Result: All 24,778 staged Asbat entries (24,778 unique URLs) integrated across 17 separate overlays. Original source catalogs, Google overlays, Sharebility overlays, and Beta navigation remain unchanged. Conservative mixed/general placements are preserved. 104 TypeScript regression tests, 18 Python integration tests, and 18 classifier tests passed; one historical-audit check remains skipped because that audit is absent. Live Primary Five Mathematics, Senior Four Biology notes, tertiary, global search, and detail navigation passed. File URL formats and destinations were validated; external availability, actual file contents, and downloads were not exhaustively checked.

## Sharebility priority integration
- [x] Audit the Sharebility records and validate conservative curriculum placements.
- [x] Emit separate provider overlays without replacing Google or source catalogs.
- [x] Test preservation, discovery, deduplication, and preview handling; check live shelves and search.

Result: 5,863 of 5,872 staged entries integrated across 17 provider overlays. Nine unsupported, malformed, image, or sign-in links remain in the original Beta catalogs and the review audit. Google overlays and source catalogs are unchanged. Live global search, Primary Four Social Studies shelf filtering, and extensionless download-manager detail navigation passed. External availability, file contents, and every download were not exhaustively checked. The independent integration review found no confirmed defects.

- [x] Import source, catalogs, styles, and hosted assets.
- [x] Verify library, radio, and television screens on desktop and phone.
- [x] Run type checks and representative source tests.
- [x] Verify live movie metadata with the saved TMDB credential.

Verification limits: Individual external radio/video streams and every document download were not exhaustively tested. Publishing is a separate user action.

## Google document classification dry run
- [x] Add a deterministic, read-only classifier with conservative fallback placements.
- [x] Test classification and strict audit matching; report missing historical verification honestly.
- [x] Generate exact counts and proposed placements without changing catalogs or app listings.

Dry-run output: `.lovable/audits/google-classification-20261213/report.json` and `report.md`.
The remix has 4,402 Google entries. The historical availability audit is absent; individual Google permissions and availability remain unverified.

## Primary Four integration pilot
- [x] Generate a read-only P4 integration overlay, preserving original records and ambiguous items.
- [x] Add P4 records to subject pages, aggregate listings, mixed shelves, and global search/detail discovery without duplicates.
- [x] Test placement and search rules; check the running mixed P4 shelf and its Google download links.

## Multi-class document rollout
- [x] Generate all class overlays in one validated, deterministic run without modifying source catalogs.
- [x] Load all overlays in shelf, search, and detail views; support level/general fallback shelves.
- [x] Test placement, preservation, and discovery; verify representative shelves in the running app.

Verification: 10 generator tests, 18 classifier tests (one historical-audit check skipped), and 56 TypeScript regression tests passed. Live P5 Mathematics, S2 Chemistry, mixed P4, primary-general, and global-search pagination checks passed. The full legacy Python suite cannot run because several imported utility scripts are absent; these are unrelated to this rollout. Google-hosted file availability and preview contents were not audited.
