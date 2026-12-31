# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

## [0.2.0] - 2026-12-31

### Added

- Macros with positional and keyword arguments, defaults, macro-to-macro
  calls, and `{% from "tpl" import name %}` imports.
- Filters: `truncate`, `urlencode`, `json`/`tojson`, `slugify`,
  `number`, `title`, `trim`, `replace`, `first`, `last`, `reverse`.
- `{% raw %}` and `{% filter %}` blocks, `loop.revindex`/`revindex0`,
  filters in `{% set %}`, and whitespace control on block tags.
- Faster cached rendering: pre-parsed filters, a single output buffer,
  borrowed value lookup, stack-based loop state, and in-place locals
  (about 1.9x on the benchmark in the README).

### Changed

- `capitalize` now lowercases the rest of the string, matching Jinja.

Tested with Blood toolchain 0.0.28 (46 tests).

## [0.1.0] - 2026-12-31

### Added

- Autoescaping HTML output by default, with explicit raw and escape filters.
- Layout inheritance, includes, loops, and conditionals.
- Filter chains including case, length, default, join, and date formatting.
- Templates compile once on registration into a node tree with pre-parsed expressions.

Tested with Blood toolchain 0.0.28.
