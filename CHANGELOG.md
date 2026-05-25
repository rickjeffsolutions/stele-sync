# CHANGELOG

All notable changes to SteleSync Pro will be documented here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-05-09

- Hotfix for the NecroGIS export regression introduced in 2.4.0 — county assessors using the legacy `.ngx` format were getting malformed coordinate blocks on any record with a hyphenated surname. Sorry about that one (#1337)
- Fixed inscription parser choking on pre-1920 "departed this life" notation when the interment date field was also populated
- Minor fixes

---

## [2.4.0] - 2026-03-22

- Overhauled the formatting convention normalizer to properly handle the Stanhope-Aldrich variant (convention #31) which uses inverted birth/death ordering on double-occupancy monuments — this was causing a embarrassingly large number of records to silently ingest with swapped dates (#892)
- Added batch export mode for NecroGIS-compatible CSV bundles; municipal authorities can now push entire section updates instead of row-by-row, which should cut the pain for anyone dealing with pre-partition plot registries
- Improved duplicate stele detection across adjacent burial sections — the fuzzy match threshold was way too aggressive before and was collapsing records for people with the same name buried in the same decade
- Performance improvements

---

## [2.3.0] - 2026-01-08

- Initial support for the Quebec Civil Registry import format — took longer than expected because the pre-1994 records mix French and English inscription conventions mid-document and my parser had absolutely no opinion about that situation until now (#441)
- Digital twin metadata schema now includes a `condition_grade` field (A–D) so assessors can flag monuments that need physical intervention without leaving notes in the Excel comments column like animals
- Tightened up the OCR post-processing pipeline for weathered sandstone inscriptions; the old heuristic was hallucinating serifs on numerals and turning 1s into 7s more often than I'd like to admit

---

## [2.2.3] - 2025-08-14

- Emergency patch for a character encoding issue that was corrupting diacritical marks in French-Canadian surnames during the normalization pass — `Bélanger` was coming out as `B langer` in about 30% of cases and I only found out because someone emailed me a very politely worded complaint
- Pinned the NecroGIS schema version to 4.1.2 in the export header; apparently county systems downstream were rejecting files that omitted this and nobody told me until now