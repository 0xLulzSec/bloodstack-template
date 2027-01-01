# bloodstack-template

<p>
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-crimson?style=flat-square&labelColor=0d1117" alt="Blood 0.0.28"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-7ee787?style=flat-square&labelColor=0d1117" alt="MIT license"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-Keep%20a%20Changelog-79c0ff?style=flat-square&labelColor=0d1117" alt="Changelog"></a>
</p>

A Jinja-style template engine in **pure Blood Lang**: autoescaping HTML by
default, layout inheritance, includes, macros, loops, conditionals and
filters. No FFI, no dependencies — one Blood package, one binary.

Templates compile once on `Engine.add` into a node tree with pre-parsed
expressions and pre-parsed filters. Rendering a cached template walks the
tree and writes into one growable buffer, borrowing instead of cloning
wherever a value is only read: the host context is never deep-cloned per
render, a `for` loop over a context list borrows the list and binds its
variable by index (no clone of the list or of each item), and path
output, conditions, `is defined` and `|length` read the value in place.
On the canonical 50-user inheritance/loop benchmark
(preliminary, single machine — see Benchmark) that is 50 heap
allocations per cached render, down from 1,308.

## Install

No release tag exists yet for this package (local development version 0.4.0), so there is no pinned install command to copy today. Clone the repository next to your project and vendor it as a path dependency in `package.blood`:

```blood
Dep { name: "bloodstack_template", source: .Path { path: "../bloodstack-template" }, caps: [] }
```

Path dependencies must be workspace members: put a `workspace.blood`
at the common ancestor of your project and the clone, declaring both
(a bare `../bloodstack-template` path dependency without it is refused by the
toolchain):

```blood
Workspace {
    members: ["app", "bloodstack-template"]
    toolchain: "0.0.28"
}
```

That is, `app/` (your project; replace `app` with its directory name)
sits next to `bloodstack-template/` under that ancestor, and the `Dep` above goes in
`app/package.blood`. If your layout differs, adjust the member names
and the `Dep` path together so both still resolve to workspace members.


## Quick start

```blood
namespace app

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    let e = bloodstack_template.Engine.new()
    e.add("base", "<html><title>{% block title %}Default{% endblock %}</title><body>{% block content %}{% endblock %}</body></html>")
    e.add("page", "{% extends \"base\" %}{% block title %}{{ title }}{% endblock %}{% block content %}<h1>{{ title | upper }}</h1>{% endblock %}")

    let c = bloodstack_template.ctx()
    c.insert("title", bloodstack_template.text("Hello"))

    let html = match e.render("page", c) { .Ok(v) => v, .Err(m) => "error: ${m}" }
    std.sys.Stdio.write_out("${html}\n")?
}
```

One-off rendering without an engine:

```blood
let out = bloodstack_template.render("Hi {{ name }}!", context)
```

## Context values

Context is a `Map<str, Value>`. Build values with the helpers:

| Helper | Value |
|---|---|
| `text("Ana")` | string |
| `int(7)` | integer |
| `boolean(true)` | boolean |
| `list(vec_of_values)` | list |
| `.Map(map)` | nested object |
| `safe("<b>x</b>")` / `.Safe(s)` | markup already escaped; never re-escaped |
| `.Float(1.5)`, `.Null` | float / null |

Nested access uses dot paths: `{{ user.name }}`, `{{ items.0 }}`.

### Strict mode (opt-in)

The **default engine is lenient**: a name that is not in the context
renders as empty text, is falsy, and iterates as empty. Strict mode
is opt-in per engine:

```blood
let e = bloodstack_template.Engine.new_strict()
// or: let e = bloodstack_template.Engine.new(); e.set_strict(true)
// or one-off: bloodstack_template.render_strict(source, context)
```

In strict mode an undefined variable, attribute, index, or loop
field is a render error everywhere it is used — output, conditions,
loops, `{% set %}`, arithmetic, filter input, and an omitted
required macro or caller argument. Two forms keep working by
design: `is defined` / `is not defined`, and the `default` filter
applied directly to the undefined path
(`{{ nickname | default("none") }}`). An unknown filter is an
error in both modes.

The HTML context lint described under "Output and autoescaping" has
two tiers. Tier A — output in a tag-name, attribute-name, or
event-handler position (including meta/SMIL name-choosing values
and ambiguous merged positions), where no encoding can be safe —
is rejected with `UnsafeContext` in **every** engine except an
explicit `LintMode.Off`, including the default lenient one, at
`add_checked`/`render` time. Tier B
composition rules (`|raw`/macro/captured markup in an attribute, a
plain value in an unquoted or URL attribute, non-JSON output in
`<script>` and the `<style>`/comment/RCDATA/srcdoc equivalents)
are enforced in strict mode; in the default engine the compat
writer keeps those positions safe instead. All engine switches can
be set declaratively with `EngineOptions`
(`Engine.new_with(options)`, presets `EngineOptions.strict()` and
`EngineOptions.sandbox()`, builders `with_strict`,
`with_allow_raw`, `with_context_lint`, `with_template_allowlist`);
the lint policy is `LintMode.Auto` (tier B exactly in strict mode,
the default), `LintMode.On` (both tiers always), or `LintMode.Off`
— the only escape hatch, explicit in host code and unsafe for
untrusted templates. The two switches are independent — the full
`LintMode` × strict matrix (wave6 z03 commit 3, one named
`lint_matrix_*` test per cell) is:

| `LintMode` | strict | Tier A | Tier B | Undefined variable |
|---|---|---|---|---|
| `Auto` (default) | off | rejected | compat writer | renders empty |
| `Auto` | on | rejected | rejected | error |
| `On` | off | rejected | rejected | renders empty |
| `On` | on | rejected | rejected | error |
| `Off` | off | compat writer | compat writer | renders empty |
| `Off` | on | compat writer | compat writer | error |

`Engine.new()` is `Auto` + lenient and `Engine.new_strict()` is
`Auto` + strict; the `EngineOptions.strict()` and
`EngineOptions.sandbox()` presets are `On` + strict, so
`EngineOptions.strict().with_strict(false)` lands in `On` +
lenient (tier B still rejected), not `Auto`. Explicit `Off` is
never overridden by strict — `Off` + strict still renders
tier-A/tier-B positions through the compat writer — and `Off`
disables only the lint, never strict-undefined. The setters
(`set_strict`, `set_context_lint`) move one switch at a time and
do not cross-couple.

## Syntax

### Output and autoescaping

```jinja
{{ name }}            {# HTML-escaped #}
{{ html | raw }}      {# unescaped #}
{{ html | escape }}   {# explicit escape #}
```

Autoescaping is context-aware. At compile time a small HTML state
machine classifies every output node by its lexical position —
HTML text, quoted/unquoted attribute, URL attribute, event-handler
attribute, `<script>`/`<style>` element, style attribute, RCDATA
(`<title>`/`<textarea>`), comment, srcdoc, and tag-name /
attribute-name positions — and the writer escapes accordingly in
every mode: plain values are escaped `& < > " '` in text and quoted
attributes, attribute-encoded (spaces, `=`, backtick, quotes become
numeric entities) in unquoted attributes, and scheme-validated
first in URL attributes (`href`, `src`, `action`, …), so a plain
`javascript:` or `//host` value becomes `#` even without `| url`.

The context lint rejects positions no escaping can make safe in
every mode (tier A), and in strict mode also compositions whose
safety belongs to another context (tier B):

```jinja
<a href="{{ link | url }}">{{ label }}</a>   {# safe: whole-URL check #}
<a href="/u/{{ name | urlsegment }}/edit">   {# safe: proven component #}
<script>var x = {{ value | json | raw }};</script>  {# safe #}
<{{ tag }} {{ attr }}>                       {# UnsafeContext: dynamic names #}
<button onclick="{{ handler }}">             {# UnsafeContext: event handler #}
<a href="{{ link }}">                        {# UnsafeContext in strict: needs |url #}
<div class={{ cls }}>                        {# UnsafeContext in strict: needs |attr #}
<a title="{{ badge() }}">                    {# UnsafeContext: macro in attribute #}
<script>var x = {{ value }};</script>        {# UnsafeContext: needs |json|raw #}
```

- Dynamic tag/attribute names and event-handler interpolation have
  no safe encoding. Use literal allowlist branches
  (`{% if tag == "div" %}<div>…{% endif %}`), conditional literal
  attributes, and `data-*` attributes bound from a static script.
- `| url` validates a whole URL (http/https/mailto/tel/relative
  only; `javascript:`, `data:`, `//host`, and tab/case-disguised
  schemes become `#`). It (and `| cssurl`) is valid only as the
  entire attribute/`url()` value: a literal prefix/suffix or a
  second output that could assemble a scheme or authority from
  fragments (`href="{{ x | url }}:alert(1)"`, `href="/{{ x }}"`)
  is rejected in strict mode and neutralized by the compat
  writer in every other mode. Producer slots (include, block,
  call/filter block) carry their slot context and are floored by
  the writer the same way (JSON literal in `<script>`, `safe_url`
  in a URL attribute, escaped in `srcdoc`); a fragment body
  (macro, capture, call/filter block, block override, included
  template) that ends inside a non-text context is rejected
  tier-A instead of re-annotating the following output as text,
  and importing a macro enforces the lint of its source template. `| urlencode` / `| urlsegment` / `| query`
  encode one URL *component* (`/` included) and are accepted by the
  lint only after a literal path/query prefix that already fixes
  the scheme. Never sanitize a URL with `| replace`.
- `| json` is plain text, so its quotes are escaped on output and it
  cannot break out of a quoted attribute; in an unquoted attribute
  the writer attribute-encodes it. Inside `<script>` write
  `{{ value | json | raw }}` explicitly; the encoder escapes
  `< > & '`, space, `=`, backtick, and U+2028/U+2029 as `\uXXXX`,
  so the raw form cannot close the script element, and NaN/Infinity
  anywhere in the value is a `JsonNonFinite` error. Never add
  `| raw` in an attribute — the lint rejects it.
- `| attr` encodes a value for an *unquoted* attribute (and is the
  safe route for macro output in an attribute: `{{ badge() | attr }}`),
  `| js` is a quoted JS string literal (`| js | raw` inside
  `<script>` only), `| css` / `| cssident` escape CSS values and
  identifiers for `<style>` and style attributes, `| cssurl`
  scheme-validates then CSS-escapes a `url(...)` value, and
  `| srcdoc` encodes already-safe HTML into an `srcdoc` attribute
  (plain text input is an error). CSS sub-contexts are classified
  the way the browser reads them: character references in a style
  attribute (`url&#40;`), CSS escapes (`\75rl(`, `@\69mport`),
  comments (`/*c*/behavior:`), and strings are decoded/stripped
  before deciding whether an output sits in `url()`/`@import`,
  `expression()`/`behavior`, a declaration value, or a selector;
  a long literal value cannot push the classifying opener out of
  the analysis window. In the default engine a plain style value
  passes through only when it matches an inert-value grammar
  (keywords, dimensions, hex colors, quoted font names, and
  allowlisted functions such as `rgb()`/`calc()`/`var()`);
  property/selector injection shapes (`background-image:
  image-set("...")`, `red !important`, `.a:hover`) are escaped
  whole or replaced with an inert placeholder in selector
  position. Meta `http-equiv`/`name` keywords are matched after
  full character-reference decoding (long numeric references
  included; an undecodable keyword fails closed), and the compat
  writer guards the whole refresh grammar (`0;url=`, `0,`,
  `0 `, leading C0 controls) against dangerous targets.
- Safe markup (`safe(...)`, a macro result, a `{% set %}` capture)
  is a distinct type, and escaping it is a no-op: `| escape` is
  idempotent, so safe values are never escaped twice. `Safe` only
  survives structure-whole transforms (entity-verbatim
  `upper`/`lower`/`title`, `join`/`replace`/`~` that escape the
  plain side); every slicing operation — `first`/`last`/`list`,
  `truncate`, `capitalize`, `reverse`, looping over the string —
  downgrades to plain text (for `truncate`/`capitalize`, the
  visible text with tags stripped and entities decoded), never a
  `Safe` fragment of a split entity or tag. Known residual:
  `| json | upper` corrupts `\u003c` into `\U003C`, because `json`
  is plain text without provenance. When a
  filter or `~`/`+` mixes plain text into safe markup — a `join`
  item or separator, a `replace` argument, a concatenated value —
  the plain part is escaped first unless it is itself safe, and
  the result stays safe. `loop.cycle(...)` returns the picked
  value with its own type, escaped on output like any other value.
  Never mark user data with `safe(...)`. Safe markup is safe for
  HTML *text*: when a macro result or capture reaches an attribute,
  URL, script, style, RCDATA, srcdoc, foreign-content, or CDATA
  position through a loop variable, a macro parameter, an include,
  or inheritance, the writer re-encodes it for that position
  instead of writing it raw (a final `| raw` or a final
  `| attr`/`| escape`/`| srcdoc` keeps its explicit meaning).

Lint model, stated plainly: control flow is a may-analysis — an
`if` merges every branch end state (plus the fall-through state
without an `else`), and a `for` body is linted from its entry
state and again from the merged entry-or-after-one-iteration
state, so a context one branch or iteration opens cannot hide
behind another; past eight distinct possible states the position
is ambiguous and dynamic output there is rejected, and total
lint work is budgeted by source size so nested loops cannot make
compilation exponential. Macro, set-block, filter-block, and
call-block bodies are linted as text fragments and their call
site must be a text position; a block/include slot inside a tag
or attribute is rejected. Foreign content (SVG/MathML) is
tracked with an element stack: HTML integration points
(`foreignObject`, `desc`, MathML text integration points) return
to HTML rules, breakout start tags pop foreign content as the
HTML parser does, self-closing syntax and CDATA sections are
recognised there, and safe-markup producers may not emit into
foreign text, where an HTML breakout tag would mutate the tree.
`<noscript>`, `<xmp>`, `<iframe>`, `<noembed>`, and `<noframes>`
content likewise receives no safe-markup producer. A URL
component filter is accepted only after a literal prefix that
provably fixes the scheme and host — an entity, backslash, or
whitespace in the prefix, a protocol-relative prefix, a bare
scheme (`javascript:`), and data in host position
(`https://{{ host | urlencode }}`) are all rejected. SMIL
`values`/`to`/`from`/`by` on animate/set elements, `srcset`, and
`xlink:href` are URL positions. Host-supplied `safe(...)` values
are trusted in HTML text — that is the host's explicit assertion
— and are re-encoded like any safe markup in other positions.

### Untrusted templates

A template author who can write `| raw` can output anything, so for
untrusted templates use the sandbox profile and a context that holds
no secrets:

```blood
let e = bloodstack_template.Engine.new_strict()
e.set_allow_raw(false)                       // |raw / |safe is an error
let allowed = Vec.new<str>()
allowed.push("partials/card".clone())
e.set_template_allowlist(allowed)            // include/extends/import
```

The `EngineOptions.sandbox()` preset is strict, disables `|raw`,
enforces the context lint, and denies include/extends/import
until the host names an allowlist with
`with_template_allowlist(...)`; the host's own entry-template
render is not restricted. Imports are *without context* by
default (as in Jinja); write
`with context` explicitly to share the render context. Source size
(1 MiB), output size (8 MiB), render steps, recursion depth, and the
registered-template count are budgeted and reported as errors.

### Filters

| Filter | Example | Result |
|---|---|---|
| `upper` / `lower` / `capitalize` / `title` | `{{ name \| upper }}`, `{{ city \| upper("tr") }}` | `ANA`, locale-aware |
| `trim` | `{{ "  x  " \| trim }}` | `x` |
| `length` (aliases `len`, `count`) | `{{ items \| length }}` | `3` |
| `default("none")` (alias `d`) | `{{ nickname \| default("none") }}` | `none` |
| `join("-")` | `{{ tags \| join("-") }}` | `a-b` |
| `truncate(10)` / `truncate(10, "..")` | `{{ long \| truncate(10) }}` | `hello...` |
| `urlencode` | `{{ query \| urlencode }}` | `a%20b%2Fc%3Fd%3De%26f` |
| `url` | `{{ link \| url }}` | safe href value, or `#` |
| `attr` / `js` / `css` / `cssident` / `cssurl` / `srcdoc` | `{{ v \| attr }}` | context-encoded value |
| `urlsegment` / `query` | `{{ v \| urlsegment }}` | one URL component, `/` encoded |
| `json` (alias `tojson`) | `{{ user \| json }}` | `{"name":"Ana"}` |
| `slugify` | `{{ headline \| slugify }}` | `halo-dunia-2026-baru` |
| `number` / `number(2)` | `{{ price \| number(2) }}` | `1,234.57` |
| `replace("a", "o")` | `{{ name \| replace("A", "o") }}` | `ona` |
| `first` / `last` / `reverse` | `{{ items \| first }}` | first item |
| `date("%Y-%m-%d")` | `{{ ts \| date("%Y-%m-%d %H:%M:%S") }}` | UTC, unix seconds |
| `dateparse("%Y-%m-%d")` | `{{ "2024-02-29" \| dateparse }}` | unix seconds, strict |
| `raw` / `safe`, `escape` / `e` | | |
| `abs`, `int`, `float`, `string`, `list` | `{{ "-5" \| int + 1 }}` | `-4` |
| `sort`, `unique`, `sum`, `min`, `max` | `{{ xs \| sort \| join("-") }}` | sorted list |
| `wordcount`, `striptags` | `{{ html \| striptags }}` | text only |

Filters chain: `{{ headline | slugify | upper }}`, bind tighter than
operators, work in any expression (`{% if xs | length > 2 %}`), and
take expression arguments (`{{ nickname | default(fallback) }}`). An
unknown filter is a render error, not silently ignored. Argument
counts are validated when the template compiles (an argument a
filter does not take is an error), and argument types are checked
at render: for example `truncate` needs a non-negative integer
length and a string ending, `number` needs a number and 0–6
decimals, `date` needs a whole-second unix timestamp and a
string format, `dateparse` needs a date string and a string
format, the case filters and `slugify` take an optional locale
string,
`join` needs a list/map/string and a string separator, and
`replace` needs two strings with a non-empty search string.

Notes:

- `truncate` cuts at a word boundary and, like Jinja, leaves strings up
  to 5 characters over the limit whole.
- `urlencode` percent-encodes one URL component: everything except
  unreserved characters, `/` included, so `//host` and `../` cannot
  smuggle structure through a component.
- `url` validates a whole URL for a quoted `href`/`src`: only
  http, https, mailto, tel, and relative references survive.
- `json` output is plain text (its structural quotes are escaped on
  output, so it cannot break out of an attribute); `<`, `>`, `&`,
  `'`, space, `=`, backtick, and U+2028/U+2029 inside strings are
  written as `\u003c`-style escapes, and NaN/Infinity is an error.
  Use `| json | raw` inside `<script>` only.
- `default` follows Jinja: it replaces an undefined/null value, or
  any falsy value with `default("x", true)`. `0`, `false` and `""`
  are real values and are kept otherwise.
- `slugify` transliterates Latin (including Latin Extended and
  Vietnamese), Greek, Cyrillic, Armenian, and Georgian letters
  to ASCII (`Crème brûlée` -> `creme-brulee`, `Straße` ->
  `strasse`, `Αθήνα` -> `athina`, `Москва` -> `moskva`), folds to
  lowercase, drops combining marks onto their base letter, turns
  runs of anything else into one `-`, and drops edge dashes.
  Scripts with no Latin transliteration here (CJK, Arabic,
  Hebrew, Indic) collapse to separators rather than being
  guessed at.
- `length`, `truncate`, `capitalize`, `upper`/`lower`/`title` count
  and case-map characters, not bytes. Case mapping is the full
  Unicode 15.1 default mapping for every cased codepoint,
  including multi-character mappings (`ß` -> `SS`, `İ` -> `i` +
  U+0307, `ﬀ` -> `FF`), titlecase mappings distinct from
  uppercase (`ǆ` -> `ǅ`, `ß` -> `Ss`), and the context-sensitive
  final sigma (`ΟΔΟΣ` -> `οδος`). The optional locale argument
  (`upper("tr")`) applies Turkic (`tr`/`az`: `i` -> `İ`,
  `I` -> `ı`) and Lithuanian (`lt`) tailorings; other well-formed
  BCP 47 tags use the Unicode default, and a malformed tag is a
  render error. Slicing (`first`/`last`/`list`/
  `truncate`/`reverse`, looping over a string) cuts on grapheme
  clusters, so combining marks, flags, and ZWJ emoji sequences
  are never split; visible text for `Safe` slicing decodes named
  and numeric entities the way the HTML parser does (surrogates
  and C1 controls included).
- Integer arithmetic is exact i64: `+`/`-`/`*`/`//`/`**`, `sum`,
  `abs`, and `| int` never round through f64 above 2^53, and
  overflow is a render error, never a trap or a silent wrap
  (`i64::MIN % -1` is `0`).
- `number` groups thousands with commas and rounds to the given number
  of decimals (0 by default, at most 6).
- `date` / `dateparse` are proleptic Gregorian, UTC, years
  0000-9999, with English day/month names. Directives: `%Y %y %C
  %m %b %h %B %d %e %j %a %A %w %u %U %W %G %g %V %H %k %I %l %M
  %S %f %p %P %z %Z %s %F %T %R %r %D %n %t %%`. Both directions
  are strict and fail-closed: an unknown directive, a bare
  trailing `%`, an impossible date (`2023-02-29`, `1900-02-29`,
  April 31), a weekday or repeated field that disagrees with the
  date, a 12-hour time without AM/PM, a leap second, a non-zero
  `%f`, trailing input, or a fractional timestamp is a render
  error — nothing rolls over or truncates silently. `%y` uses
  the POSIX pivot (69-99 -> 1969-1999, 00-68 -> 2000-2068)
  unless `%C` pins the century; `%Z` parses only `UTC`/`GMT`
  (other zone names are ambiguous) and `%z` parses `Z`, `+HHMM`,
  and `+HH:MM` within -12:00..+14:00.

### Conditionals

```jinja
{% if user.admin %}admin{% elif user %}member{% else %}guest{% endif %}
{% if a and b %}...{% endif %}
{% if not banned %}...{% endif %}
{% if n > 10 %}big{% endif %}
```

Comparisons: `==`, `!=`, `>`, `<`, `>=`, `<=` (numbers numerically,
text lexicographically, chained comparisons like `1 < n < 10` work),
plus `in` / `not in` for lists, maps, and substrings, and
`is defined` / `is not defined` / `is none`. Expressions also support
arithmetic (`+ - * / // % **`, string/list `+`, `~` concatenation),
parentheses, list literals, indexing (`items[0]`, `user["name"]`),
float literals, and the conditional form
`{{ "big" if n > 5 else "small" }}`. Division by zero is a render
error. Truthiness: `null`, `false`, `0`, empty string, empty list and
empty map are falsy.

### Loops

```jinja
{% for u in users %}
  {{ loop.index }}. {{ u.name }}{% if loop.last %}!{% endif %}
{% endfor %}
```

`loop.index` (1-based), `loop.index0`, `loop.revindex`, `loop.revindex0`,
`loop.first`, `loop.last`, `loop.length`, `loop.depth`/`depth0`,
`loop.previtem`/`nextitem`, and `loop.cycle("odd", "even")`. Loops
nest, the inner `loop` shadows the outer one, and the loop variable
does not leak after `{% endfor %}`. An `{% else %}` section renders
when the iterable is empty. Iterating a map walks its keys in sorted
order, `{% for k, v in map %}` unpacks key/value pairs (and list
items unpack the same way), and iterating a string walks its
characters.

### Macros

```jinja
{% macro card(title, body="-") %}
  <article><h2>{{ title }}</h2><p>{{ body }}</p></article>
{% endmacro %}

{{ card("Hello") }}
{{ card("Hello", body=page.body) }}
```

- Arguments are positional or keyword (`name=value`); defaults are
  evaluated in the caller's scope and may reference earlier
  parameters. The exception is a macro imported without context
  (the default): its defaults see only earlier parameters, never
  the caller's context or locals. Extra positional arguments collect into `varargs`,
  extra keywords into `kwargs`, as in Jinja. Giving one parameter
  twice (positional plus keyword, or a repeated keyword) is a render
  error; an omitted required argument renders as empty.
- A macro sees the render context and its own arguments, not the
  caller's local variables. Values inside the body are escaped as they
  render, so the call result is safe markup: it can be passed to
  another macro, stored with `{% set %}`, tested in `{% if %}`, and
  filtered (`{{ card("Hello") | upper }}`) without double-escaping.
- Macros can call other macros, including siblings from the template
  they were imported from. An unknown macro and runaway recursion
  are render errors, never a panic.
- Macros, imports, and `{% set %}` assignments at the top level of a
  child template are available inside its blocks, and a child
  template's macro shadows a parent macro of the same name.
- Call blocks pass a body the macro renders with `caller()`; the
  body runs in the caller's scope and can take arguments:
  `{% call(item) list() %}<li>{{ item }}</li>{% endcall %}` with
  `{{ caller(name) }}` inside the macro.

Import macros from another registered template:

```jinja
{% from "macros" import card, badge as b %}
{{ card("Hello") }}{{ b("new") }}
```

Macros defined by an included template stay inside that include; they do
not leak back into the including template.

### Include and layout inheritance

```jinja
{% include "partials/card" %}

{% extends "base" %}
{% block title %}My page{% endblock %}
{% block content %}...{% endblock %}
```

Blocks not overridden keep the parent content. Inheritance chains
work, `{{ super() }}` inside an override renders the parent version
of the block (through every level of the chain), the parent name may
be an expression (`{% extends layout %}`), comments may precede the
`extends` tag, `{% endblock title %}` names are checked, a duplicate
block name in one template is an error, and
`{% block content required %}` errors when a child does not override
it. Includes accept a list of fallback names, `ignore absent`, a
dynamic name, and `without context`; an included template's blocks
are its own — the including page's overrides do not leak into it.

Template names are registry keys, never filesystem paths.
Traversal-shaped names — `.` or `..` segments, a leading or
trailing slash, an empty segment, a backslash, a drive/scheme
colon, or a control character — are rejected at `render`,
`include`, `extends`, and `import`, including dynamic include
names taken from context data and even with `ignore absent`
(that option covers absent templates, not invalid names).
Ordinary names such as `partials/card` and `emails/welcome.html`
are fine, and encoded forms are never decoded: `%2e%2e/secret`
is just an absent registry key.

### Comments, set, raw, filter blocks

```jinja
{# not rendered #}
{% set total = items | length %}
{% set greeting %}hi {{ name }}{% endset %}
{% set shout | upper %}hi {{ name }}{% endset %}
{% with who = name %}{{ who }}{% endwith %}
{% raw %}{{ name }} stays literal{% endraw %}
{% filter upper %}hi {{ name }}{% endfilter %}
```

### Whitespace control

A `-` next to a tag delimiter trims whitespace on that side; it works on
output tags, comments, and block tags alike. A `+` is an explicit
no-trim marker.

```jinja
a  {{- name -}}  b

{%- if admin -%}
  shown without the surrounding blank lines
{%- endif %}

{% for x in items -%}
  {{ x }}
{%- endfor %}
```

## Errors

Rendering returns `Result<str, str>`: an unknown template, include,
parent or macro, an unclosed tag, an unknown tag or filter, a bad
expression, a bad macro call, division by zero, and excessive
recursion are errors with a message, never a panic.

The `*_typed` variants (`Engine.render_typed`,
`Engine.render_str_typed`, `Engine.add_checked_typed`,
`render_typed`, `render_strict_typed`) return
`Result<str, TemplateError>` instead: `kind()` / `kind_name()`
(`Parse`, `Undefined`, `UnsafeContext`, `LimitExceeded`,
`NotFound`, `InvalidName`, `NotAllowed`, `Filter`, `Render`),
`message()`, `template_name()`, `context()` (the HTML position for
`UnsafeContext` errors, e.g. `event-handler attribute onclick`),
and `line()` / `column()` (0 when the failing node has no known
source span — nodes do not carry spans yet).
`lint_template(source)` / `Engine.lint(source)` check one source
string for unsafe HTML output positions without rendering it.

## Known limits

- Tier-A lint (dynamic tag/attribute names, event-handler
  interpolation, meta/SMIL name-choosing values, ambiguous merged
  positions) is enforced in the default engine too; only explicit
  `LintMode.Off` renders those, through the compat writer, and it
  is unsafe for untrusted templates. Tier-B composition rules
  remain strict-mode (or `LintMode.On`); see the lint approximation
  note under "Output and autoescaping" (branch sequencing,
  fragment bodies, foreign content).
- The default engine is lenient: an unset variable renders as empty
  text. `Engine.new_strict()` / `render_strict` makes undefined
  variables, attributes, indexes, and omitted macro arguments
  render errors, except under `is defined` and the `default`
  filter (see "Strict mode").
- No dictionary literals, slicing, `is odd`/`is even` tests,
  `loop.changed`, recursive loops, `{% do %}`, `{% autoescape %}`
  (autoescaping is always on; use `| raw` per value), or
  `{% trans %}`. Indexing takes a literal key (`items[0]`,
  `user["name"]`), not a variable.
- Case tables are pinned to Unicode 15.1; codepoints assigned
  by later Unicode versions pass through unmapped until the
  tables are regenerated. `slugify` transliterates the scripts
  listed under Filters; other scripts become separators. The
  `date`/`dateparse` filters are UTC-only with English day/month
  names and years 0000-9999; named time zones other than
  UTC/GMT are rejected rather than guessed.
- Blocks always see the surrounding loop variables (Jinja's
  `scoped` behaviour); the `scoped` modifier is accepted and is a
  no-op.
- Macro/include/inheritance nesting is capped at 64 levels,
  template tag nesting at 200, and expression nesting at 200;
  total fan-out work (loop iterations, macro/caller/`super()`
  calls, includes) is budgeted per render, so exponential
  self-rendering ends in an error rather than running forever.
  Deeply nested context values stop recursing in display, JSON,
  and output helpers past a fixed depth.

## Benchmark

> **Preliminary — single machine, untagged version, exit criteria not
> yet cleared.** The figures below describe this package at manifest
> version 0.4.0 before any release tag exists, measured in one session
> on one dedicated machine (details below). They have not been
> reproduced on a second machine, which the umbrella
> [BENCHMARKS.md](https://github.com/0xLulzSec/bloodstack/blob/main/BENCHMARKS.md)
> exit criteria require before a headline claim, so do not quote them
> as a headline result. Harness and per-round raw output:
> [benchmarks/template](https://github.com/0xLulzSec/bloodstack/tree/main/benchmarks/template)
> and
> [results-2026-12-31-template-fix.md](https://github.com/0xLulzSec/bloodstack/blob/main/benchmarks/results-2026-12-31-template-fix.md).
> The earlier ~6× tuning-round figure and the 1.9× cached / 14× fresh
> second-machine figures describe earlier package versions and are
> retired for this package; do not quote them.

Canonical workload: a base template (197 bytes) and a page template
that extends it (269 bytes; 466 bytes of source total), a 50-user
context, layout inheritance with two blocks, `upper` and `length`
filters, a loop with `loop.index`, a per-user conditional, and
autoescaped fields; output is 2,922 bytes. "Cached" is
compile-once, render-many on both sides (registered once with
`Engine.add` here; a compiled template object reused on the other
side, autoescape on). "Fresh" parses/compiles plus renders on
every iteration — not identical work: this package re-registers
both base and page templates every iteration, while Jinja2
recompiles only the page and serves the base from its loader, so
the fresh ratio is conservative for this package but must not be
described as same-work. Seven interleaved rounds on one instabox machine
(4 vCPUs, 8 GiB RAM, load average 0.08–0.41 during the run),
Blood 0.0.28 release build, this package at 0.4.0, Python 3.13.5,
Jinja2 3.1.6; 3,000 cached renders and 1,000 fresh renders per
round, warm-up first, in-process timing. The correctness sample
matched on both sides in every round
(`sample_len=2922`, `sample_fnv=718559575` in the raw output).
Ratios describe this template, context size, feature mix, and
machine only.

| Metric (median ns/render) | This package | Jinja2 3.1.6 | Ratio |
|---|---:|---:|---:|
| Cached render | 12,738 | 136,025 | 0.09× |
| Fresh parse + render | 39,277 | 1,067,127 | 0.04× |

Fresh median corrected 2026-12-31: the seven raw rounds give
39,277, not the 39,066 first published (39,066 was the round-6
value; ratio unchanged at 0.04×).

Cached ranges across the seven rounds: 12,340–13,576 here and
134,076–136,580 for Jinja2. An earlier merged build regressed
cached rendering to 615,431 ns/render on this workload because
the host context, the loop list, and each loop item were
deep-cloned on every render (1,308 heap allocations per render);
the context and loop items are now borrowed and the loop
variable is bound by index (50 allocations per render), which
restored and extended the win without dropping any feature. No claim is made for other
templates, context sizes, feature mixes, or machines.

## Development

```bash
blood check
blood test    # 224 tests declared in source (221 in tests.blood,
              # 3 in fuzz_tests.blood), including deterministic
              # parser fuzz and XSS negative tests (cycle/filter
              # taint, json in attributes, urlencode/url schemes,
              # sandbox) and source/output budget caps
cd examples && blood run     # example app
```

> CI is a pilot, not a release gate: `.github/workflows/ci.yml` runs
> `blood check` and `blood test` with Blood 0.0.28 on `ubuntu-24.04`
> for every push and pull request, and its first run passed at
> `d0f1393`. It is probe-non-gate until a deliberately broken change
> is shown to fail it, a second OS cell exists, and the check is
> required for merge; no release claim rests on it yet.

Requires Blood 0.0.28+. Blood is pre-alpha; APIs may change with the
language.

## Changelog

See [CHANGELOG.md](CHANGELOG.md). Versions follow semantic versioning;
each release states the Blood toolchain it was tested against.

## License

MIT (`SPDX-License-Identifier: MIT`; see [LICENSE](LICENSE) and
[NOTICE](NOTICE)). Security reports: see [SECURITY.md](SECURITY.md).
