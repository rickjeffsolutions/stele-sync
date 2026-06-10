# SteleSync Pro — CHANGELOG

All notable changes to this project will be documented in this file.
Format loosely based on Keep a Changelog (loosely — Radek knows I gave up on strict semver after the v2.3 disaster).

---

## [Unreleased]

- still figuring out the bulk export thing, don't ask

---

## [2.7.1] — 2026-06-09

<!-- patch release, was supposed to go out Friday but Oleg broke the staging deploy again -->
<!-- fixes for issues that snuck through in 2.7.0 like three weeks ago, #CR-2291 -->

### Fixed

- **ConventionMapper**: corrected field normalization for multi-script epitaph entries (bug introduced in 2.7.0, ref ticket #SSP-441)
  - był błąd z polskimi znakami diakrytycznymi, szczególnie ą/ę/ź — teraz naprawione
  - latinize fallback was silently dropping diacritics instead of mapping them, reported by Fatima on May 28
- **SyncEngine**: fixed race condition in batch commit handler when processing >200 records concurrently
  - исправлено: deadlock при одновременном обновлении индекса и записи в основную базу
  - this was the silent data loss bug — yes, the one from #SSP-389 that we "fixed" in 2.6.x and apparently didn't
- **ComplianceReporter**: date range filter was off by one day (UTC boundary issue, classic)
  - TODO: ask Dmitri if this also affects the German regional export format, I think it does
- Fixed NullPointerException in `stele_record_validator.py` line ~847 when input record has no `inscription_text` field
  - 847 is not a magic number, it just happens to be that line. coincidence.
- **UI**: column widths in the Convention Preview pane no longer reset on every panel refresh (infuriating, took me 4 hours to find this)

### Changed

- **ConventionMapper**: updated default mappings for ISO 15924 script codes — added Hanb, Kore, Jpan as valid passthrough targets
  - poprzednia wersja mapera odrzucała te kody jako "unknown", co było głupie
- Bumped `lxml` dependency from 4.9.1 to 4.9.4 (security, see CVE somewhere, Radek sent the link)
- Compliance notes in export now include the processing timestamp in ISO 8601 with explicit UTC offset
  - nie tylko "UTC" — pełny offset, bo audytorzy narzekali w Q1

### Compliance Notes

<!-- zrobione na potrzeby audytu 2026-Q2, wymagania przyszły od Zuzanny 2026-05-14 -->

- Records flagged under `retention_policy: EPHEMERAL` are now hard-deleted from the sync queue after 72h instead of soft-deleted
  - this matches the updated data handling addendum signed off... sometime in April I think. check the legal folder.
  - **NOTE**: if you're running an older export daemon this will break things — see migration notes below
- Added `compliance_schema_version: "2.1"` field to all outbound JSON payloads
  - старая версия была "2.0" с октября 2024, давно пора обновить

### Migration Notes

If upgrading from 2.7.0 directly:

1. Run `./scripts/migrate_queue_flags.py --dry-run` first. Seriously. Do the dry run.
2. The `convention_map_v2.json` config file has two new required fields — `script_passthrough_policy` and `null_handling_mode`. The app will crash on startup without them. Defaults are in `docs/convention_map_schema.md` (which I need to update, TODO by 2026-06-15).
3. пожалуйста, сделайте бэкап перед апгрейдом, я не шучу

---

## [2.7.0] — 2026-05-19

### Added

- Convention Mapper v2: full rewrite of the field normalization pipeline
- Bulk sync jobs now support pause/resume (finally, only been on the backlog since #SSP-201)
- Export profiles: save and reload custom column/filter configurations

### Fixed

- Various stability fixes in the record diff engine
- Memory leak in long-running daemon mode (was bad, like, really bad)

### Changed

- Minimum Python version bumped to 3.11
- `stele_config.yml` schema updated — old configs will emit deprecation warnings

---

## [2.6.3] — 2026-03-31

### Fixed

- Hot patch for the inscription encoding regression introduced in 2.6.2
- Encoding was broken for anyone using Windows-1252 source files (so, half our enterprise users apparently)
- исправлена кодировка, извините всех

---

## [2.6.2] — 2026-03-18

### Fixed

- ConventionMapper crashing on empty `alternate_names` arrays
- SyncLog rotation was not compressing old files, disk usage growing unbounded since forever

### Changed

- Updated compliance export template for DE/AT regional format (sent by Hanna, JIRA-8827)

---

## [2.6.1] — 2026-02-04

### Fixed

- Minor UI fixes, tooltip text corrections
- Fixed broken link in the onboarding wizard pointing to deleted docs page

---

## [2.6.0] — 2026-01-20

### Added

- Initial support for multi-repository sync (experimental, don't use in prod yet)
- Dark mode (Radek kept asking, here you go Radek)
- Webhook triggers on sync completion events

### Breaking Changes

- Config key `sync.batch_size_limit` renamed to `sync.max_batch_records` — old key still works but will be removed in 2.8.x
- REST API: `/api/v1/conventions/remap` endpoint signature changed, see API docs

---

## [2.5.x and earlier]

Older entries archived to `CHANGELOG_pre26.md` — ask Oleg if you need them, I'm not maintaining two files.

<!-- last updated 2026-06-09 ~1:50am, going to sleep -->