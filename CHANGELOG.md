# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

- Library shape for registry listing (bloodbank): removed `entry` from the
  library manifest, declared `caps: []` (smallest true set; see manifest),
  moved the example program to the `examples/` workspace member, and pinned
  the toolchain in `workspace.blood`.

## [0.3.0] - 2026-12-31

### Added

- `{{ super() }}` in block overrides, dynamic `{% extends layout %}`,
  comments before `extends`, checked `{% endblock name %}`, duplicate
  block detection, and `{% block name required %}`.
- Call blocks with `caller()` (including caller arguments),
  `{% import "tpl" as ns %}` namespace imports, imported macros
  calling their home-template siblings, and `with`/`without context`
  on imports and includes.
- Macro `varargs`/`kwargs`; macro calls in any expression position
  (arguments, `{% set %}`, `{% if %}`) returning safe markup
  (new `Value.Safe` variant and `safe()` helper).
- Child-template top-level imports and `{% set %}` available in
  blocks; child macros shadow parent macros.
- Includes with fallback name lists, `ignore missing`, and dynamic
  names; include block overrides no longer leak across the boundary.
- Expressions: arithmetic, `~`, chained comparisons, `in`,
  `is defined`/`is none`, ternary form, list literals, indexing,
  float literals, filters in any expression with expression
  arguments, and unknown filters as errors.
- `{% for %}...{% else %}`, map iteration and tuple unpacking,
  `loop.depth`/`previtem`/`nextitem`/`cycle`, `{% set %}` blocks,
  and `{% with %}`.
- Filters: `abs`, `int`, `float`, `string`, `list`, `sort`,
  `unique`, `sum`, `min`, `max`, `wordcount`, `striptags`.
- UTF-8-correct `length`/`capitalize`/`upper`/`lower`/`title`/
  `truncate`/`slugify` (previously `capitalize` on a multibyte
  first letter panicked), negative-timestamp `date` handling with
  `%a %A %b %B %e %I %p %j %%` directives, and tag-close delimiters
  inside string literals.

### Changed

- Giving a macro parameter twice is now an error; extra arguments
  collect into `varargs`/`kwargs` instead of erroring.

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
