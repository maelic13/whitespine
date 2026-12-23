# Changelog

All notable changes to Whitespine are documented in this file. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Entries are
written for people who use the engine: short and plain.

A change is added under *Unreleased* when it lands. A release gives that section
its number and date.

## [Unreleased]

### Changed

- With several ways to checkmate, the engine now prefers the faster one, and when
  it is losing it holds out longer.

## [1.4.0] - 2026-04-29

This release repairs the evaluation, which had been judging some positions wrongly.

### Added

- `Threads` option, so that programs which expect it can set it. Only one thread is
  supported.

### Changed

- The king is kept out of the centre only while the *opponent* still has a queen.
  Before, any queen on the board counted.

### Removed

- The options `MaxDepth`, `Syzygy50MoveRule` and `SyzygyPath`. The two Syzygy options
  never had any effect.

### Fixed

- The bonus for pieces near the centre was wrong on many squares.
- The king's place on the board was judged with the knight's value.
- A bad position, move or option no longer crashes the engine. It reports the
  problem and goes on.
- The engine now closes properly when the chess program closes the connection.

## [1.3.3] - 2026-03-26

### Changed

- Better release builds and version numbers, and a clearer README.

### Removed

- Executable for macOS on Intel processors.

## [1.3.2] - 2025-09-16

### Removed

- The Linux `musl` executables.

### Fixed

- **Playing black, the engine planned its time from white's clock.** Thanks to
  CPagador for the report.

## [1.3.1] - 2025-06-08

### Added

- Executables for macOS (Intel and ARM), Windows on ARM and Linux on ARM.

### Changed

- The increment is now used when planning the time for a move.
- New values for the bishop, rook and queen.

### Fixed

- Draws by repetition and by the fifty-move rule are recognised more reliably.
- Captures that cannot matter are now skipped correctly in the final part of the
  search.

## [1.3.0] - 2025-05-11

### Added

- Promising moves, such as captures of valuable pieces, are searched first. The
  engine reaches its answer faster.

## [1.2.0] - 2025-05-11

The first official release: a UCI engine in Rust for Windows and Linux, which began as
a new version of [Beast](https://github.com/maelic13/beast).

### Added

- Alpha-beta search that goes deeper step by step, and follows captures and checks to
  the end.
- Evaluation by material, the centre and the distance to the opponent's king.
- Time management, fixed depth and infinite analysis.
- `Move Overhead` option.

[Unreleased]: https://github.com/maelic13/whitespine/compare/v1.4.0...HEAD
[1.4.0]: https://github.com/maelic13/whitespine/compare/v1.3.3...v1.4.0
[1.3.3]: https://github.com/maelic13/whitespine/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/maelic13/whitespine/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/maelic13/whitespine/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/maelic13/whitespine/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/maelic13/whitespine/releases/tag/v1.2.0
