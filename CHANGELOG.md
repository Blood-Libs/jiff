# Changelog

All notable changes to `Blood-Libs/jiff` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- Pure Blood (`v0.0.26`) implementation of `jiff` with `caps: []`, `0 unsafe`, `0` external dependencies, compatible with native LLVM, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **O(1) Proleptic Gregorian Calendar & ISO 8601 Week Dates (`calendar.blood`):**
  - Loop-free Neri-Schneider `date_to_epoch_days` / `epoch_days_to_date` across `-9999..=9999`, Falk Hüffner / Ben Joffe branchless `is_leap_year`, `days_in_month`, `days_in_year`, `day_of_year`, `Weekday`, and bijective `ISOWeekDate` (`from_date`, `to_date`, `weeks_in_year`, `in_long_year`, `tomorrow`, `yesterday`).
- **Civil Types, Offsets, Timestamps & Signed Durations (`civil.blood`, `offset.blood`, `timestamp.blood`, `math128.blood`):**
  - Compact `@derive(Copy, Eq, Ord, Hash)` `Date`, `Time`, `DateTime`, `Offset` (`-93599..=93599`), `Timestamp` (exact nanosecond precision, infallible projection across all offsets), and 96-bit `SignedDuration` with checked 128-bit `add`/`sub`/`mul`/`div`/`abs`/`neg`.
- **Multi-Unit `Span`, Calendar Arithmetic & 9-Mode Rounding (`span.blood`, `round.blood`):**
  - Sign-consistent `Span` with fluent builder (`Span.new().years(1).months(2).days(3).hours(4)`), `try_*` bounds checks, end-of-month clamping (`checked_add_span`/`checked_sub_span`), Temporal/Jiff `until`/`since` and `total()`.
  - Complete TC39 Temporal / Jiff `RoundMode` (`Ceil`, `Floor`, `Expand`, `Trunc`, `HalfCeil`, `HalfFloor`, `HalfExpand`, `HalfTrunc`, `HalfEven`) with increment validation across `Time`, `DateTime`, `Timestamp`, `Offset`, `SignedDuration`, and `Span` (both invariant and calendar-relative).
- **Parsers & Formatters (`iso8601.blood`, `friendly.blood`, `strptime.blood`):**
  - ISO 8601 & RFC 9557 IXDTF (`Date`, `Time`, `DateTime`, `Offset`, `Timestamp`, `ISOWeekDate`, `Span`, `SignedDuration`, and `ParsedIxdtf { datetime, offset, tz_annotation, calendar, critical_unknown }`).
  - Jiff Friendly Duration parser & formatter with `Designator` (`Compact`, `Short`, `Verbose`, `HumanTime`), `Spacing`, `Direction`, `ago` suffix, commas, HMS clock notation, ASCII `us` and UTF-8 `µs`/`μs`, and `humantime` compatibility.
  - POSIX/Jiff `strftime`/`strptime` (full specifier set + padding/case/precision flags + weekday verification) and RFC 2822 / RFC 9110 parser & formatter (obsolete zones, 2/3/4-digit years, nested comments).
- **Verification & Zero-Alloc Proofs:**
  - 24 unit, upstream vector, `@budget(max_heap_allocs: 0)` hot-path zero-allocation proofs, and `std.Tape` property & byte-fuzzing tests.
