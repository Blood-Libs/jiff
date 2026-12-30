# `jiff` for Blood (`Blood-Libs/jiff`)

Pure Blood (`v0.0.26`) high-precision datetime, calendar, span, rounding, and temporal
parsing/formatting library inspired by [`BurntSushi/jiff`](https://github.com/BurntSushi/jiff).

- **100% Pure & Portable:** `caps: []`, **0 `unsafe`**, **0 external dependencies** (only `std`),
  deterministic with no OS clock or filesystem reads, compatible with native LLVM, the Blood BIR VM,
  and freestanding `wasm32-unknown-unknown`.
- **Performance-First & Zero-Alloc Verified:** Compact `@derive(Copy)` value types (`Date`, `Time`,
  `DateTime`, `Offset`, `Timestamp`, `SignedDuration`, `Span`, `ISOWeekDate`, `Error`), O(1)
  loop-free Neri-Schneider epoch-day math, Falk Hüffner / Ben Joffe branchless leap-year check,
  exact internal 128-bit nanosecond math (`I128`), and compiler-enforced
  `@budget(max_heap_allocs: 0)` proofs across all hot byte parsers and calendar operations.

## Installation

```sh
blood pkg add github:Blood-Libs/jiff@v0.1.0
```

## Quick Start

```blood
namespace example

pub fn demo() -> bool fails { jiff.Error } {
    // Civil dates, O(1) calendar math, and end-of-month clamping
    let d: jiff.Date = jiff.Date.parse("2024-01-31")?
    let next: jiff.Date = d.checked_add_span(jiff.Span.new().months(1i32))?
    assert next == jiff.Date.new(2024i16, 2i8, 29i8)?

    // ISO 8601 week dates
    let iwd: jiff.ISOWeekDate = jiff.Date.new(2026i16, 12i8, 30i8)?.iso_week_date()
    assert iwd.to_iso_string() == "2026-W53-3"

    // RFC 9557 IXDTF with timezone & calendar annotations
    let ix: jiff.ParsedIxdtf = jiff.parse_ixdtf_strict(
        "2026-12-30T16:57:28-03:00[America/Sao_Paulo][u-ca=iso8601]"
    )?
    assert ix.to_timestamp()?.to_iso_string() == "2026-12-30T19:57:28Z"

    // Jiff Friendly Durations (parse & format)
    let sp: jiff.Span = jiff.Span.parse_friendly("2 hours, 30 minutes, 15 seconds ago")?
    assert sp.to_iso_string() == "-PT2H30M15S"
    assert jiff.SignedDuration.parse_friendly("01:02:03.456")?.as_secs() == 3_723i64

    // All 9 Temporal/Jiff RoundModes (HalfEven, HalfExpand, Ceil, Floor, Trunc, ...)
    let rounded: jiff.Time = jiff.Time.new(14i8, 37i8, 30i8, 0i32)?
        .round(jiff.RoundOptions.new().smallest(.Minute).increment(15i64))?
    assert rounded == jiff.Time.new(14i8, 45i8, 0i8, 0i32)?

    // strftime / strptime & RFC 2822
    let parsed_d: jiff.Date = jiff.Date.strptime("%Y-%m-%d is a %A", "2024-07-15 is a Monday")?
    assert parsed_d.to_iso_string() == "2024-07-15"
    let email_ts: jiff.Timestamp = jiff.parse_rfc2822_timestamp("Wed, 30 Dec 2026 19:57:28 +0000")?
    assert jiff.format_rfc2822_utc(email_ts)? == "Wed, 30 Dec 2026 19:57:28 +0000"
    true
}
```

## Architecture & Modules

| File | Responsibility |
|---|---|
| `error.blood` | Compact `@derive(Copy)` `Error`, `RangeField`, `UnitErrorKind`, `ParseErrorKind`, `FormatErrorKind` + `Error.format()` |
| `math128.blood` | Internal zero-allocation 128-bit arithmetic (`U128` / `I128`) for exact nanosecond math & 9-mode rounding |
| `calendar.blood` | O(1) Neri-Schneider `date_to_epoch_days`/`epoch_days_to_date`, Hüffner/Joffe `is_leap_year`, `days_in_month`, `day_of_year`, `Weekday`, `ISOWeekDate` |
| `civil.blood` | `Date`, `Time`, `DateTime`, calendar arithmetic (`checked_add_span`, `checked_sub_span`, `until`, `since`, month clamping, `nth_weekday*`) |
| `offset.blood` | Symmetric UTC `Offset` (`-25:59:59..=+25:59:59`, `OFFSET_UTC`, `from_hours`, `from_seconds`, `from_hms`) |
| `timestamp.blood` | Exact nanosecond `Timestamp` (`-9999..=9999`) & 96-bit `SignedDuration` with checked `add`/`sub`/`mul`/`div`/`abs`/`neg` |
| `span.blood` | `Unit` and 10-field sign-consistent `Span`, fluent builder, checked arithmetic, invariant & calendar-relative conversions and `total()` |
| `round.blood` | All 9 `RoundMode` variants (`Ceil`, `Floor`, `Expand`, `Trunc`, `HalfCeil`, `HalfFloor`, `HalfExpand`, `HalfTrunc`, `HalfEven`) over `Time`, `DateTime`, `Timestamp`, `Offset`, `SignedDuration`, `Span` |
| `iso8601.blood` | Zero-alloc ISO 8601 & RFC 9557 IXDTF byte parsers (`Date`, `Time`, `DateTime`, `Offset`, `Timestamp`, `ISOWeekDate`, `Span`, `SignedDuration`, `ParsedIxdtf`) + canonical formatters & `std.Show` |
| `friendly.blood` | Zero-alloc Jiff friendly duration parser (all unit aliases, `us`/`µs`/`μs`, commas, `ago`, HMS, `humantime`) + `Designator` (`Compact`, `Short`, `Verbose`, `HumanTime`), `Spacing`, `Direction`, HMS printer |
| `strptime.blood` | POSIX/Jiff `strftime` & `strptime` (`%Y`, `%y`, `%C`, `%m`, `%d`, `%e`, `%H`, `%k`, `%I`, `%l`, `%M`, `%S`, `%f`, `%.f`, `%3f`, `%6f`, `%9f`, `%N`, `%p`, `%P`, `%a`, `%A`, `%b`, `%B`, `%h`, `%j`, `%u`, `%w`, `%V`, `%G`, `%g`, `%U`, `%W`, `%q`, `%F`, `%T`, `%R`, `%D`, `%z`, `%:z`, `%::z`, `%:::z`, `%s`, `%n`, `%t`, `%%` + flags) & RFC 2822 / RFC 9110 |

## Zero-Allocation Proofs (`@budget(max_heap_allocs: 0)`)

Verified in `property_budget_tests.blood` by the Blood VM/compiler heap-allocation budget checker:
- `date_to_epoch_days` / `epoch_days_to_date` / `ISOWeekDate.from_date` / `ISOWeekDate.to_date`
- `Date.parse_bytes`, `Time.parse_bytes`, `DateTime.parse_bytes`, `Offset.parse_bytes`, `ISOWeekDate.parse_bytes`
- `Timestamp.parse_bytes` (including full RFC 9557 annotation syntax & critical-flag validation)
- `Span.parse_iso_bytes`, `Span.parse_friendly_bytes`, `SignedDuration.parse_iso_bytes`, `SignedDuration.parse_friendly_bytes`
- `strptime_bytes`, `parse_rfc2822_bytes`
- `Date.checked_add_span`, `Date.until`, `RoundMode.round_i64`, `Timestamp.round`, and failing error paths.

## Parity vs Upstream `BurntSushi/jiff`

| Capability | Status | Notes |
|---|---|---|
| Proleptic Gregorian O(1) calendar (`-9999..=9999`) | Full | Neri-Schneider epoch days + Hüffner/Joffe leap check |
| `Weekday` & `ISOWeekDate` (52/53-week years) | Full | Bijective `from_date`/`to_date`, `tomorrow`/`yesterday`, ISO parsing |
| `Date`, `Time`, `DateTime`, `Offset` (±25:59:59) | Full | `@derive(Copy, Eq, Ord, Hash)` + `std.Show` |
| `Timestamp` & `SignedDuration` (nanosecond precision) | Full | Exact 96-bit `(secs, nanos)` + 128-bit checked math |
| `Span` & calendar arithmetic (`checked_add_span`, `until`, `since`) | Full | End-of-month clamping, consistent sign, `total()` |
| All 9 `RoundMode` variants & `increment` validation | Full | `Time`, `DateTime`, `Timestamp`, `Offset`, `SignedDuration`, `Span` (invariant & relative) |
| ISO 8601 & RFC 9557 (IXDTF) parser/formatter | Full | `[IANA/Name]`, `[±HH:MM]`, `[u-ca=...]`, `[!...]` critical flag |
| ISO 8601 Durations (`P...T...`) | Full | Fractional time units to nanosecond precision |
| Jiff Friendly Durations (`Compact`, `Short`, `Verbose`, `HumanTime`, HMS, `ago`) | Full | All Jiff & `humantime` labels, ASCII `us` + UTF-8 `µs`/`μs` |
| `strftime` / `strptime` + RFC 2822 / RFC 9110 | Full | All listed specifiers, flags, weekday validation, nested RFC 2822 comments |
| IANA TZDB binary (`tzif` / `/usr/share/zoneinfo`) & `ZonedDateTime` DST rules | Out of scope (v0.1) | Omitted intentionally to keep `caps: []` pure, zero-I/O, and tiny for freestanding WASM32; fixed `Offset` + RFC 9557 `TzAnnotation` are fully supported |
| OS wall clock (`Timestamp::now`) | Out of scope (v0.1) | Omitted intentionally to preserve `caps: []` determinism; callers pass explicit timestamps |

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

## License & Credits

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for attribution to
`BurntSushi/jiff` (`eb889a8b953a774e516261690222dfc84f49b7b4`, `Unlicense OR MIT`) and the
underlying calendar/standards references.
