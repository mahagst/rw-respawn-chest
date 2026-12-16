# Changelog
All notable changes to RespawnChest are documented here.  
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);  
versioning follows [SemVer](https://semver.org/).

## [2.0.2] - 2026-12-16
### Changed
- Target Plugin API raised to **0.9.4.5**.

## [2.0.1] - 2026-12-16
### Changed
- Target Plugin API raised to **0.9.4**.
- README / AGENTS docs cleaned up; repo links use `mahagst`.
- Build targets Java **25**.

## [2.0.0] - 2026-09-18
### Changed
- Large refactor: refill logic moved into `RefillService` (plugin stays lifecycle/commands).
- Templates kept in RAM after load/update; RESET no longer re-reads items from SQLite.
- Startup identity uses `World.getStorage(id)` (drop if missing); no full `getAllStorages` scan.
- Pending due / tick / state transitions clarified; stronger DB write error handling.
- Ready delay after world init adjusted for safer storage checks.

## [1.3.0] - 2026-09-18
### Added
- `/refill-list` -- registered chests with details (nearest-oriented).
### Changed
- Timers and `next_refill` use **world time** (pause / empty idle do not advance due).
- Legacy unix `next_refill` values migrated to world time on startup.
- Idle chests stay quiet (no always-on work when nothing is pending).

## [1.2.6] - 2026-09-17
### Added
- Per-world SQLite (`<WorldName>.db`) with one-shot migrate from legacy `refill.db`.

## [1.2.5] - 2026-09-17
### Fixed
- Startup cleanup no longer drops chests when storage is only temporarily unavailable.
- Identity checks and retries before deleting registered rows.

## [1.2.4] - 2026-09-15
### Added
- Template `modifier` column (Legendary etc.); existing templates stay valid as Normal.
- Idempotent `SqliteSchema.ensureColumn` for schema evolution.

## [1.2.1] - 2026-09-13
### Changed
- Packaging / workspace tooling adjustments.

## [1.2.0] - 2026-09-09
### Changed
- Template item replace uses transactions; clearer failure handling.
- Admins get chat feedback when a template save fails.

## [1.1.1] - 2026-09-08
### Changed
- `/make-refill` on an already registered chest updates the interval only (no re-register).
- Command docs and `plugin.yml` website link clarified.

## [1.1.0] - 2026-09-08
### Added
- First public GitHub release: look-at-chest refill registration and silent RESET.
- Commands: `/make-refill`, `/refill-update`, `/refill-now`, `/refill-remove`, `/refill-info`.
- RAM set of registered storage IDs on the loot hot path; SQLite only when arming pending.
- MIT license.

[2.0.2]: https://github.com/mahagst/rw-respawn-chest/compare/v2.0.1...HEAD
[2.0.1]: https://github.com/mahagst/rw-respawn-chest/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/mahagst/rw-respawn-chest/compare/v1.3.0...v2.0.0
[1.3.0]: https://github.com/mahagst/rw-respawn-chest/compare/v1.2.6...v1.3.0
[1.2.6]: https://github.com/mahagst/rw-respawn-chest/compare/v1.2.5...v1.2.6
[1.2.5]: https://github.com/mahagst/rw-respawn-chest/compare/v1.2.4...v1.2.5
[1.2.4]: https://github.com/mahagst/rw-respawn-chest/compare/v1.2.1...v1.2.4
[1.2.1]: https://github.com/mahagst/rw-respawn-chest/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/mahagst/rw-respawn-chest/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/mahagst/rw-respawn-chest/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/mahagst/rw-respawn-chest/releases/tag/v1.1.0
