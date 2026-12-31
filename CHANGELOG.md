# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

### Performance

- Cached rendering no longer deep-clones the host context, the
  compiled template, a `for` loop's list, or each loop item: the
  context is threaded through rendering as a borrow, a loop over a
  context list borrows the list and binds its variable by index,
  and path output, conditions, `is defined` and a leading `|length`
  read values in place. On the canonical 50-user
  inheritance/loop benchmark, heap allocations per cached render
  fall from 1,308 to 50, with byte-identical output. On the
  dedicated benchmark machine the canonical rerun measures
  cached rendering at a 12,738 ns median against Jinja2's
  136,025 ns (0.09x) and fresh parse+render at 39,066 ns
  against 1,067,127 ns (0.04x), seven interleaved rounds. Semantics are
  unchanged; clones remain where a value must be owned (expression
  results, `set`/`with`/macro bindings, multi-variable loop
  unpacking, loops over computed or local lists, call-block scope
  capture).

### Security

- Differential-review hardening of the context lint: the HTML
  scanner no longer crashes on punctuation in an attribute value
  prefix (`~`, backslash, backtick) and treats form feed as HTML
  whitespace, so `xlink:href` is recognised as a URL position.
  A URL component filter now requires a prefix that provably
  fixes scheme and host — entity prefixes (`javascript&#58;`,
  `&#47;&#47;host`), protocol-relative and backslash prefixes,
  bare schemes, and data in host position are rejected. Control
  flow is a may-analysis (branch end states merge; loop bodies
  are re-linted from the after-one-iteration state; total lint
  work is budgeted), so an `onclick` context opened by one branch
  or iteration cannot hide behind another. Safe markup reaching
  an attribute/URL/script/style/RCDATA/srcdoc/foreign/CDATA
  position through a loop variable, macro parameter, include, or
  inheritance is re-encoded for that position at write time.
  Foreign content is tracked with an element stack (integration
  points, breakout tags, self-closing syntax, CDATA), safe-markup
  producers are rejected in foreign text and in
  noscript/xmp/iframe/noembed/noframes rawtext, SMIL
  `values`/`to`/`from`/`by`, `srcset`/`imagesrcset`,
  `archive`/`classid`/`icon` are URL positions, inappropriate
  rawtext end tags (`</scriptx>`) and script double-escape
  (`<!--<script>...</script>`) no longer end a script element,
  and template names reject dot/space-only segments and segments
  ending in a dot or space. Breaking: `EngineOptions.sandbox()`
  now denies include/extends/import until an allowlist is named,
  and safe markup is no longer written raw outside HTML text
  (use a final `|attr`/`|escape`/`|srcdoc`, or `|raw` where the
  lint allows it).
- Context-aware autoescaping + strict HTML context lint: a compile-
  time HTML state machine classifies every output node (text,
  quoted/unquoted/URL/event-handler/style/srcdoc attributes,
  script/style elements, RCDATA, comment, tag-name and
  attribute-name positions). The writer attribute-encodes plain
  values in unquoted attributes and scheme-validates plain values
  in URL attributes in every mode; strict mode (or `LintMode.On`)
  additionally rejects dynamic tag/attribute names, event-handler
  interpolation, `|raw`/macro/captured markup in attributes, plain
  values in unquoted/URL attributes, and non-JSON output in
  `<script>` (plus style/comment/RCDATA/srcdoc equivalents) as
  `UnsafeContext` errors. One existing expectation changed with
  it: `|json` in an *unquoted* attribute is now attribute-encoded
  instead of HTML-escaped.
- `EngineOptions` (`Engine.new_with`, `strict()`/`sandbox()`
  presets, `with_*` builders) and structured `TemplateError`
  (`*_typed` render APIs, `lint_template`/`Engine.lint`) with
  kind/message/template/HTML-context fields.
- New filters `|cssident`, `|cssurl` (scheme validation, then CSS
  escaping), and `|srcdoc` (safe-HTML input only). `|json` now
  escapes U+2028/U+2029 and rejects NaN/Infinity with a
  `JsonNonFinite` error instead of emitting `null`.

- Luna wave-2 (S15) follow-ups: case transforms on safe markup are
  entity-aware (`&lt;` no longer becomes `&LT;`), and
  `escape|replace("&lt;", "<")` cannot resurrect markup.
- Blocks are collected from top-level AST nodes only, so a block
  inside a comment, raw section, `if`, or macro body is never a
  ghost override; closing tags are validated (`endblock` name must
  match, `endfor x`/`endif x`/`else x` are parse errors), and a
  closing tag inside a string literal, comment, or raw section no
  longer ends a block early.
- `loop.*` is a closed namespace inside a loop (unknown fields are
  undefined, never a context lookup), `loop.previtem.name` walks the
  item, and reserved names (`loop`, `true`, ...) are rejected for
  set/with/for/caller/import-alias bindings. `{% set %}` and macro
  definitions inside a filter block no longer leak out.
- New context filters `|attr` (unquoted attribute), `|js` (quoted JS
  string, `|js|raw` in `<script>` only), `|css`, and
  `|urlsegment`/`|query` aliases for component encoding.
- `number` rejects non-finite/out-of-exact-range values and `date`
  rejects timestamps outside years 0000-9999 instead of overflowing.
- Strict mode also rejects: `for` over a non-iterable, direct
  list/map output, cross-type ordering, `|raw` on a list/map, and
  child-template content outside blocks. Filter chains are capped
  at 32. Imports now inherit macros from the source template's
  parent chain (most-derived wins).

## [0.4.0] - 2026-12-31

### Security

- `loop.cycle()` returns the picked value with its own taint instead
  of marking it safe markup; filter taint is no longer sticky, and
  arguments a filter mixes into safe markup (`replace`, `truncate`,
  `join`) are escaped first. `default` inherits the picked value's
  taint.
- `| json` is plain text, not safe markup, so its structural quotes
  cannot break out of a quoted attribute; use `| json | raw` inside
  `<script>` only. The encoder also escapes space, `=` and backtick.
- `| urlencode` encodes `/`, so `//host` and `../` cannot smuggle
  URL structure through a component. New `| url` filter validates a
  whole URL for quoted `href`/`src` (http/https/mailto/tel/relative
  only, everything else becomes `#`).
- Sandbox profile: `Engine.set_allow_raw(false)` makes `|raw`/`|safe`
  an error, and `Engine.set_template_allowlist(...)` restricts which
  templates include/extends/import may resolve. Imports are now
  without context by default (Jinja semantics), and a without-context
  macro's parameter defaults cannot read the caller's context/locals.
- Scope fixes: `{% set %}` inside an include no longer leaks back,
  and a call-block body runs with the caller's macros, not the
  called macro's home macros. Duplicate/reserved macro and parameter
  names and bad import aliases are parse errors.
- Equality is typed (`1 != "1"`, null/missing `!= ""`,
  `true != "true"`), and `default` follows Jinja semantics (only
  undefined/null, or falsy with `default("x", true)`).
- Cache: `Engine.add_checked` validates before swapping (a broken
  replacement keeps the working template), plus `remove`/`clear`/
  `len` and a registered-template budget. Template source is no
  longer stored after compilation.
- README: autoescaping is documented as not context-aware, with the
  unsafe positions spelled out.
- Strict mode is opt-in (`Engine.new_strict`, `Engine.set_strict`,
  `render_strict`); the default engine stays lenient. In strict
  mode an undefined variable, attribute, index, or loop field and
  an omitted required macro/caller argument are render errors,
  except under `is defined` and as the direct input of `default`.
- Template names are validated as registry keys, never paths:
  traversal-shaped names are rejected at render, include, extends,
  and import, including dynamic names and with the ignore-absent
  option (`ignore absent` spelling added; the older spelling keeps
  working).
- Escaping safe markup is idempotent, and plain text mixed into
  safe markup by `join`, `replace`, `truncate`, or `~`/`+`
  concatenation is escaped first; safe items in a joined or
  escaped list are not escaped twice.
- Filter argument counts are validated at compile time and
  argument types at render (`truncate`, `number`, `date`, `join`,
  `replace`); extra or mistyped arguments are errors instead of
  being silently ignored or coerced.
- Recursion and work budgets: `super()` counts toward the depth
  cap, expression nesting (`not`/unary/ternary/filter chains and
  long operator chains) is capped at compile time, the exponent
  magnitude is capped, total fan-out steps are budgeted, and
  deeply nested context values stop recursing in display/JSON/
  output helpers. An include `without context` no longer wipes
  the caller's local variables.
- Cached rendering performance restored on the canonical workload
  (466-byte base+page source, 50 users, 2,922-byte output): the
  loop item list was deep-cloned per iteration and by
  `loop.index`, regressing cached render to about 615,000
  ns/render; loop state is now two counters with the item list
  stored once per loop. Measured median 37,372 ns/render cached
  against Jinja2 3.1.6 at 135,614 on one instabox machine, seven
  interleaved rounds, byte-identical sample (see README).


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
