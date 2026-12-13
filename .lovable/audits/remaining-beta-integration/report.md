# Remaining Beta provider integration audit

The actual source catalogs and emitted overlays were verified, rather than relying on the earlier handoff counts.

| Provider | Integrated records | Overlay files | Manual review |
| --- | ---: | ---: | ---: |
| TutorView | 11,615 | 11 | 3 |
| ExoticNotes | 5,583 | 1 | 0 |
| Teacher.ac | 3,748 | 9 | 0 |
| Mukalele | 3,684 | 17 | 0 |
| Total | 24,630 | 38 | 3 |

Fresh generation to a temporary directory matched all 38 committed overlays byte-for-byte. Source catalogs and permanent overlays were not modified. Provider reports include source matching, classification, and conservative fallback decisions; placements.json records actual emitted destinations by URL.

## TutorView manual review

All three excluded items are in p7-notes. Their file-details query contains literal `##`, which becomes a URL fragment. The strict batch validator rejects fragments. Original Beta records remain unchanged. No replacement URLs have been invented or silently substituted; external file availability has not been established.

Titles:
- ##P7-SCIENCE-NOTES-TERM-ONE-2020.pdf
- ##P.7-LESSON-NOTES-MATHS-2020.pdf
- ##P.7-LESSON-NOTES-MATHS-2020(1).pdf

## Verification scope

Python checks passed: 5 remaining-batch tests, 10 class-generation tests, 18 shared-classifier tests, 4 Asbat tests, and 4 Sharebility tests. One shared-classifier check remains skipped because the historical availability audit is absent.

All 40 TypeScript provider regression tests passed (16 remaining-batch, 13 Asbat, 11 Sharebility). Full-catalog tests were run with one worker and a 60-second per-test allowance, because building the real search index exceeded the default five-second test allowance.

The existing Beta site-menu and library-link suites also passed all 16 tests, confirming retained provider menus and link handling.

The earlier Google class and Primary Four integration suites passed all 17 tests. Total TypeScript regression checks in this verification: 73 passed.

Live-browser shelf filtering, thumbnail links, document detail navigation, original-file URLs, visible download controls, global search discovery, and return-to-search navigation passed for all four providers, including Teacher.ac.

The additional Primary Seven global-search pagination check did not complete: the page returned “Library search is unavailable. Please try again.” and a fetch error. Automated pagination tests passed, but live pagination remains unverified pending a successful catalog fetch. This run does not establish which individual fetch failed.

URL validation and visible download controls do not establish external file contents, permissions, availability, successful downloads, or fully loaded reader contents. New Documents (Beta) remains unchanged by user decision.
