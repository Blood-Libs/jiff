# Third-Party Notices and Attribution

This package (`jiff`) is an independent, clean-room port and implementation of ISO 8601 /
RFC 9557 (IXDTF) civil datetimes, nanosecond timestamps, fixed UTC offsets, multi-unit spans,
calendar arithmetic, TC39 Temporal 9-mode rounding, Jiff friendly durations, `strftime`/`strptime`,
and RFC 2822 / RFC 9110 parsing and formatting written in pure Blood `v0.0.26` (`caps: []`,
zero `unsafe`, zero I/O, zero external dependencies, compatible with native LLVM, the Blood BIR VM,
and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### `BurntSushi/jiff`
- **Repository:** <https://github.com/BurntSushi/jiff>
- **Commit studied:** `eb889a8b953a774e516261690222dfc84f49b7b4`
- **Original License:** Dual-licensed under `Unlicense OR MIT`
- **Original Copyright:** Copyright (c) 2015 Andrew Gallant

Type bounds (`-9999..=9999`, symmetric `Offset` ±25:59:59, symmetric `Span` limits,
sign-consistent `Timestamp` / `SignedDuration`), calendar arithmetic (`checked_add_span`,
end-of-month clamping, `until`/`since`), 9-mode `RoundMode` semantics, ISO 8601 / RFC 9557 IXDTF
grammar, Jiff friendly duration designator tables and HMS syntax, `strftime`/`strptime` flags and
specifiers, RFC 2822 rules, and reference test vectors were studied from `BurntSushi/jiff` and
re-implemented idiomatically in pure Blood.

## Algorithms & Standards Implemented Clean-Room

- **Neri & Schneider (2023)** — Euclidean Affine Functions for O(1) branchless proleptic Gregorian
  date ↔ Unix epoch day conversions.
- **Falk Hüffner / Ben Joffe** — 3-instruction branchless proleptic Gregorian leap-year check.
- **Howard Hinnant** — Proleptic Gregorian and ISO 8601 week-date algorithms.
- **TC39 Temporal Proposal** — `RoundNumberToIncrement`, sign-consistent multi-unit spans, and
  calendar difference semantics.
- **ISO 8601**, **RFC 3339**, **RFC 9557 (IXDTF)**, **RFC 2822**, and **RFC 9110 (HTTP-date)**.
