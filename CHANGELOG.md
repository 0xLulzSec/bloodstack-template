# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

### Added

- Full Unicode 15.1 case mapping for `upper`/`lower`/
  `capitalize`/`title`: every cased codepoint, multi-character
  mappings (ß -> SS, İ -> i + U+0307, ﬀ -> FF), titlecase
  mappings distinct from uppercase (ǆ -> ǅ, ß -> Ss), and
  context-sensitive final sigma. Optional locale argument with
  Turkic (`tr`/`az`) and Lithuanian (`lt`) tailorings; a
  malformed locale tag is a render error. Internal HTML/CSS/URL
  comparisons stay ASCII-folded, as their specifications require.
- `dateparse` filter: strict proleptic-Gregorian UTC parsing to
  unix seconds (ISO week dates, %U/%W week dates, day-of-year,
  English month/weekday names, UTC offsets), with impossible
  dates, disagreeing fields, ambiguous 12-hour times, leap
  seconds, and trailing input all rejected.
- `.github/CODEOWNERS` (`* @0xLulzSec`); security reports now go
  to anonymous@rebirth666.com (see SECURITY.md).

### Changed

- `slugify` transliterates Latin Extended/Vietnamese, Greek,
  Cyrillic, Armenian, and Georgian in addition to Latin-1, and
  ß/æ/œ/þ now expand (`strasse`, `aesop`, `oeuvre`, `th...`)
  instead of collapsing to one letter.
- `date` formatting is strict: unknown directives and a bare
  trailing `%` are render errors instead of being copied
  through, fractional timestamps are rejected instead of
  truncated, `%Y` zero-pads to four digits, and `%j` zero-pads
  to three. New directives: %C %U %W %G %g %V %u %w %k %l %f %P
  %z %Z %s %F %T %R %r %D %n %t. 7 qc3 tests added (224
  declared); one qc2-era assertion that expected an unknown
  directive to pass through now expects the error.

### Fixed

- QC2 Luna wave23 residuals re-verified against the main tree
  (the hardening/qc-pass snapshot had regressed it, 162 vs 209
  tests; main code/tests are restored under the pinned CI):
  CDATA inside a foreign script/style now keeps the parent
  script/CSS context instead of inert cdata text; the writer
  floor encodes a raw quote/RCDATA closer inside a Safe value
  reached through the no-op |escape in a quoted attribute,
  RCDATA or foreign text (existing entities preserved, never
  double-encoded); CSS url-bearing functions (image-set,
  cross-fade, image, element, paint, nested url()) are URL
  positions even without a literal url(; out-of-range integer
  and float literals are parse errors instead of silent 0/inf;
  the UTF-8 decoder validates continuation bytes, overlong
  forms, surrogates and the U+10FFFF ceiling (invalid becomes
  U+FFFD); byte-buffer decode failures surface U+FFFD instead
  of an empty fail-open string. Tier-A masking, producer
  flooring and fragment scheme/host assembly already held on
  main and gained regression tests. 8 qc2 tests added (217
  declared).

## [0.4.0] - 2026-12-31

### Changed

- README install section no longer names a pinned install command:
  no release tag exists yet (the `[0.4.0]` entry below is a
  changelog version, not a tagged release), so installation is
  vendor/path until the shipped gate. The test count is now labeled
  as declared in source, the benchmark section as
  preliminary/single-machine/untagged, and CI as a probe-non-gate
  pilot whose first run passed at `d0f1393`. No behavior change.

### Fixed

- URL assembly differential: the fragment guard now reads
  literal neighbours the way their consumers do, so a scheme
  or authority assembled through character references
  (`{{ x }}&Tab;:alert(1)`, `{{ x }}&#58alert(1)`,
  `{{ x }}&sol;host`, `&#47;{{ x }}`), tab/LF/CR stripping
  (` /{{ x }}`, `/\t{{ x }}`), scheme completion
  (`{{ x }}t:alert(1)`), CSS escapes in url() (`\:`), or the
  quoted meta-refresh / css url() forms (`url='/{{ x }}'`,
  `url("/{{ x }}")`, `@import "/{{ x }}"`) is neutralized in
  the compat writer and strict-rejected for whole-url and
  slugify forms, instead of rendering the assembled
  `javascript:`/protocol-relative value. Inert neighbours
  (component paths, `.html`/`?t=1:2` suffixes, whole https
  urls, entity text inside a rawtext style element) still
  render unchanged. 4 negative tests added (209 declared).
- Wave23 residual (GG20-04/05/07/08/09/10): CSS sub-context
  classification now decodes character references in style
  attributes, CSS escapes, comments, strings, and CDO/CDC
  before deciding url()/@import vs expression()/behavior vs
  declaration vs selector, and tail truncation keeps a
  synthetic opener marker so a long url()/expression()/
  behavior value cannot decay into ordinary CSS; meta keyword
  matching decodes long numeric and named references (unknown
  or truncated keywords fail closed) and the compat writer
  guards the comma/whitespace/C0 refresh grammar; merged-state
  dedup keys are length-prefixed per field and list element,
  so delimiter-bearing attribute values cannot forge another
  state's key and drop a meta-refresh or foreign-style state;
  the compat plain-CSS-value check is an allowlist grammar
  (inert tokens and functions only), so `image-set("...")`
  property injection, `!important`, and selector injection no
  longer pass as "inert", while `rgb()`/`calc()`/`var()`/font
  stacks/hex colors still do; i64 `+`/`-`/`*`/`//`/`**`,
  `sum`, `abs`, and `|int` are exact above 2^53 with checked
  overflow as a render error (never a trap); visible-text
  entity decoding handles surrogates (U+FFFD), C1 remapping,
  and named references, slicing cuts on grapheme clusters,
  `|cssident` escapes `-0a`/lone `-`, and `add_checked` with
  an enforced-lint failure keeps the previous working
  template. 31 negative tests added (205 declared).
- Wave23 differential: a tier-A lint violation can no longer be
  masked by an earlier tier-B one in merged branch states or the
  second `for` iteration; include/block/call/filter producers
  carry their slot context and are writer-floored in non-text
  positions instead of emitting raw markup; fragment bodies that
  end inside a script/style/attribute/handler context are
  tier-A rejected; imported macros enforce their source
  template's lint; whole-url filters (`|url`, `|cssurl`) are
  strict-rejected and compat-neutralized when a literal
  prefix/suffix or another output could assemble
  `javascript:`/`data:`/`//host` from fragments. 18 negative
  tests added (174 declared).
- Audit 2026-12-31: `|escape`/`|attr`/`|srcdoc` no longer bypass
  contextual encoding (URL attributes still get `safe_url`,
  unquoted attributes still get `attr_encode`, srcdoc is
  double-encoded inert text); HTML tokenizer desyncs fixed for
  `<!>`/`<!->` bogus comments, foreign `<svg><style>`/`<script>`
  content (not rawtext, breakout tags still break out, style/script
  context kept), and `{% block %}` bodies now merge their end state
  into the following context instead of dropping it; `css_escape`
  writes a leading digit as its hex codepoint (`\30 `, not decimal
  `\48 `); integer/float equality, ordering, arithmetic, and `sum`
  are exact for i64 values above 2^53 instead of rounding through
  f64; `format_date` and tag scanning no longer slice inside a
  UTF-8 character; `truncate`/`first`/`last` over `Safe` markup
  downgrade to plain text.

### Breaking

- Tier-A context lint is now fail-closed by default (wave6 z03
  commit 1): dynamic output in tag-name, attribute-name, or
  event-handler positions — including partial names, macro/capture
  output in those positions, meta `http-equiv`/`charset` and SMIL
  `attributeName` values, and ambiguous branch-merge positions —
  is an `UnsafeContext` error at `add_checked`/`render` in the
  default lenient engine and one-off `render()`, not only in
  strict mode. Migration: literal allowlist branches for tag
  names, conditional literal attributes, `data-*` attributes bound
  from a static script for handlers. `LintMode.Off` is the only
  escape hatch (compat writer still neutralizes: JSON literals in
  handlers, `x-blocked` names); tier-B composition rules and the
  compat writer for URL/unquoted/meta-refresh/xmlns positions are
  unchanged in the default engine.
- `Safe` slicing filters downgrade to plain text (wave6 z03
  commit 2): `first`/`last`/`list` over safe markup yield `Text`
  characters (consistent with looping over a safe string, so
  `x | escape | list | join("")` now double-escapes), and
  `truncate`/`capitalize` over safe markup return the truncated/
  capitalized visible text (tags stripped, entities decoded) as
  `Text` instead of possibly split markup labelled `Safe`.
  `upper`/`lower`/`title`/`join`/`replace`/`~` behaviour is
  unchanged; `|json|upper` corrupting `\u003c` remains a known
  residual.

### Added

- Library/release shape completed (wave6 z03 commit 4):
  `package.lock` generated by `blood pkg lock` (zero locked
  dependencies, matching `deps: []`), `SECURITY.md` from the
  umbrella template with this package's exact declared surface
  (no caps, no FFI, no dependencies, no crypto/TLS; autoescape
  and context-lint escape hatches named), and
  `blood-resource.json` at the repository root (spec 1.2.0,
  experimental, topics `templates`/`html`/`jinja`/`ssr`,
  version matching the manifest). The library manifest already
  had no `entry` and `caps: []` with the example in the
  `examples/` workspace member; `NOTICE` already carried
  `SPDX-License-Identifier: MIT` with no third-party components.
  No fictional install pin: the README and the resource usage
  command stay path-dependency until a real tag exists, and the
  freeze-version decision is batched for the final approval, so
  no version bump here. README test count corrected to 156.
- `LintMode` × strict matrix pinned by named tests (wave6 z03
  commit 3): one `lint_matrix_*` test per cell (`Auto`/`On`/`Off`
  × lenient/strict), each probing tier A, tier B, and an
  undefined variable, plus setter non-cross-coupling and preset
  mapping (`Engine.new()` = `Auto` + lenient,
  `Engine.new_strict()` = `Auto` + strict,
  `EngineOptions.strict()`/`sandbox()` = `On` + strict). The
  matrix table is documented under "Strict mode" in the README.
  No behaviour change: explicit `LintMode.Off` remains the only
  escape hatch, strict never overrides it (`Off` + strict
  renders tier-A/tier-B positions through the compat writer),
  and `Off` disables only the lint, never strict-undefined.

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
  136,025 ns (0.09x) and fresh parse+render at 39,277 ns
  against 1,067,127 ns (0.04x), seven interleaved rounds
  (fresh median corrected 2026-12-31 from the raw rounds;
  39,066 was the round-6 value). Preliminary, single machine,
  untagged; see README Benchmark. Semantics are
  unchanged; clones remain where a value must be owned (expression
  results, `set`/`with`/macro bindings, multi-variable loop
  unpacking, loops over computed or local lists, call-block scope
  capture).

### Security

- Differential r3 hardening of the remaining HTML contexts.
  `<meta>` content is a URL/policy position when the tag is a
  refresh/CSP/content-type/x-ua-compatible/default-style/
  set-cookie meta (either attribute order, through branches and
  loops; entity/space disguises of `refresh` classify as
  refresh), `name="referrer"` content is a policy position, and
  dynamic `http-equiv`/`charset` names are rejected in strict
  mode; the compat writer neutralizes a dangerous refresh
  target to `#` in both attribute orders. `xmlns`, `xmlns:*`,
  `xml:base`, and `xlink:role`/`arcrole` are URL positions.
  HTML integration points now match the parser exactly: SVG
  `foreignObject`/`desc`/`title`, MathML text integration
  points inside `math`, and `annotation-xml` only with a literal
  `encoding="text/html"`/`application/xhtml+xml` (a padded or
  dynamic encoding, `desc` in math, and `mtext` in svg stay
  foreign). SMIL `attributeName` is a name position. CSS
  sub-contexts are tracked from the literal tail: inside
  `url()`/`@import` only `|cssurl` (or a component form) may
  output, and `expression()`/`behavior`/`-moz-binding`
  declarations take no dynamic value. The compat writer now
  floors every position, not just unquoted/URL attributes:
  event-handler and script positions receive the value as a
  JSON literal, style positions a validated CSS value or a
  whole-value CSS escape, unquoted `srcdoc` is
  attribute-encoded so nested-document spaces cannot inject
  attributes onto the iframe, tag/attribute/meta/SMIL name
  positions receive a valid non-dangerous name or an inert
  replacement, and a final `|attr`/`|escape` no longer bypasses
  URL/srcdoc/event validation (its entities decode back into
  the dangerous form). Conditional-comment output stays comment
  output. Breaking: plain values in compat event-handler/script
  positions are now JSON literals (a string `"5"` renders as
  `"5"`, not code; use `|json|raw` in script or data-*
  attributes for handlers), dynamic meta refresh/policy
  content, `xmlns`/`xml:base`, SMIL `attributeName`, and CSS
  `url()` values need the filters above in strict mode, and
  macro markup is newly allowed at true integration points
  (`annotation-xml encoding="text/html"`, SVG `title`) and
  newly rejected at false ones (`desc` in math, `mtext` in
  svg).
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
  interleaved rounds, byte-identical sample (see README;
  intermediate build, single machine, preliminary; superseded by
  the canonical rerun above).


- Library shape for registry listing (bloodbank): removed `entry` from the
  library manifest, declared `caps: []` (smallest true set; see manifest),
  moved the example program to the `examples/` workspace member, and pinned
  the toolchain in `workspace.blood`.

- Tested with Blood 0.0.28.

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
  (about 1.9x cached on the benchmark workload as measured for
  that version; historical — see README Benchmark for current,
  preliminary figures).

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
