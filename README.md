# bloodstack-template

<p>
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-crimson?style=flat-square&labelColor=0d1117" alt="Blood 0.0.28"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-7ee787?style=flat-square&labelColor=0d1117" alt="MIT license"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-Keep%20a%20Changelog-79c0ff?style=flat-square&labelColor=0d1117" alt="Changelog"></a>
  <a href="https://github.com/0xLulzSec/bloodstack"><img src="https://img.shields.io/badge/part%20of-Bloodstack-f0883e?style=flat-square&labelColor=0d1117" alt="Part of Bloodstack"></a>
</p>

A Jinja-style template engine in **pure Blood Lang**: autoescaping HTML by
default, layout inheritance, includes, macros, loops, conditionals and
filters. No FFI, no dependencies — one Blood package, one binary.

Templates compile once on `Engine.add` into a node tree with pre-parsed
expressions and pre-parsed filters. Rendering a cached template walks the
tree and writes into one growable buffer; variable lookup borrows values
instead of cloning them, loop state is a small stack rather than a map
built per iteration, and locals are pushed and popped in place.

## Install

```bash
blood pkg add github:0xLulzSec/bloodstack-template@v0.3.0 --name bloodstack_template
```

Or vendor the package and add it as a path dependency in `package.blood`.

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

Nested access uses dot paths: `{{ user.name }}`, `{{ items.0 }}`. A name
that is not in the context renders as empty text.

## Syntax

### Output and autoescaping

```jinja
{{ name }}            {# HTML-escaped #}
{{ html | raw }}      {# unescaped #}
{{ html | escape }}   {# explicit escape #}
```

### Filters

| Filter | Example | Result |
|---|---|---|
| `upper` / `lower` / `capitalize` / `title` | `{{ name \| upper }}` | `ANA` |
| `trim` | `{{ "  x  " \| trim }}` | `x` |
| `length` (aliases `len`, `count`) | `{{ items \| length }}` | `3` |
| `default("none")` (alias `d`) | `{{ nickname \| default("none") }}` | `none` |
| `join("-")` | `{{ tags \| join("-") }}` | `a-b` |
| `truncate(10)` / `truncate(10, "..")` | `{{ long \| truncate(10) }}` | `hello...` |
| `urlencode` | `{{ query \| urlencode }}` | `a%20b/c%3Fd%3De%26f` |
| `json` (alias `tojson`) | `{{ user \| json }}` | `{"name":"Ana"}` |
| `slugify` | `{{ headline \| slugify }}` | `halo-dunia-2026-baru` |
| `number` / `number(2)` | `{{ price \| number(2) }}` | `1,234.57` |
| `replace("a", "o")` | `{{ name \| replace("A", "o") }}` | `ona` |
| `first` / `last` / `reverse` | `{{ items \| first }}` | first item |
| `date("%Y-%m-%d")` | `{{ ts \| date("%Y-%m-%d %H:%M:%S") }}` | UTC, unix seconds |
| `raw` / `safe`, `escape` / `e` | | |
| `abs`, `int`, `float`, `string`, `list` | `{{ "-5" \| int + 1 }}` | `-4` |
| `sort`, `unique`, `sum`, `min`, `max` | `{{ xs \| sort \| join("-") }}` | sorted list |
| `wordcount`, `striptags` | `{{ html \| striptags }}` | text only |

Filters chain: `{{ headline | slugify | upper }}`, bind tighter than
operators, work in any expression (`{% if xs | length > 2 %}`), and
take expression arguments (`{{ nickname | default(fallback) }}`). An
unknown filter is a render error, not silently ignored.

Notes:

- `truncate` cuts at a word boundary and, like Jinja, leaves strings up
  to 5 characters over the limit whole.
- `urlencode` percent-encodes everything except unreserved characters
  and `/`.
- `json` output is marked safe; `<`, `>`, `&` and `'` inside strings are
  written as `\u003c`-style escapes, so it is safe to embed in a page.
- `slugify` transliterates Latin-1 accents (`Crème brûlée` ->
  `creme-brulee`), folds to lowercase, turns runs of anything else
  into one `-`, and drops edge dashes.
- `length`, `truncate`, `capitalize`, `upper`/`lower`/`title` count
  and case-map characters, not bytes (case mapping covers ASCII,
  Latin-1, Greek, and Cyrillic).
- `number` groups thousands with commas and rounds to the given number
  of decimals (0 by default, at most 6).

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
  parameters. Extra positional arguments collect into `varargs`,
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
it. Includes accept a list of fallback names, an option to skip
absent templates, a dynamic name, and `without context`; an included template's blocks
are its own — the including page's overrides do not leak into it.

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

## Known limits

- An unset variable renders as empty text (there is no strict
  undefined mode); use `is defined` or the `default` filter to check.
- No dictionary literals, slicing, `is odd`/`is even` tests,
  `loop.changed`, recursive loops, `{% do %}`, `{% autoescape %}`
  (autoescaping is always on; use `| raw` per value), or
  `{% trans %}`. Indexing takes a literal key (`items[0]`,
  `user["name"]`), not a variable.
- Case mapping covers ASCII, Latin-1, Greek, and Cyrillic; slugify
  transliterates Latin-1 only. The `date` filter formats UTC with
  English day/month names.
- Blocks always see the surrounding loop variables (Jinja's
  `scoped` behaviour); the `scoped` modifier is accepted and is a
  no-op.
- Macro/include/inheritance nesting is capped at 64 levels and
  template tag nesting at 200, reported as render errors.

## Benchmark

Measured on v0.2.0. Cached (compile-once, render-many) render of one page template — a
heading with `upper`, a 20-item loop with `loop.index`, a conditional
and two escaped fields per item, and a footer; 1,280 bytes of output
per render — 5,000 renders per run, 9 paired rounds alternating order
on one shared, heavily loaded 4-core VM (load average ~18), Blood
0.0.28, this package at 0.2.0, Jinja2 3.1.6 with autoescape on and a
compiled template reused. Treat the absolute numbers as noisy and the
paired ratio as the signal. Every engine produced byte-identical
output (6,400,000 bytes per run). This is a single-machine result
for package 0.2.0 on this one template and data set; it has not
been reproduced on a second machine, it does not describe the
current 0.3.0 package (whose cached rendering regressed on the
umbrella benchmark workload — see the Bloodstack BENCHMARKS.md
canonical rerun, where the cached win claim is withdrawn), and no
claim is made for other templates, context sizes, or feature
mixes. (The umbrella benchmark in the Bloodstack
repository measures a different workload — 466-byte base+page source,
50 users, 2,922-byte output, two machines — and reports its own
scoped ratios there; do not mix the two.)

| Engine | Median | Min |
|---|---|---|
| This package, before this tuning pass | 1.125 s | 0.681 s |
| This package, current | 0.581 s | 0.206 s |
| Jinja2 3.1.6 (Python, autoescape on, compiled template) | 3.461 s | 2.170 s |

On that workload and machine only, that is roughly 1.9× faster than
this package's own previous cached-render path (median paired ratio
0.45 — a before/after tuning ratio, not a comparison against
Jinja2) and a ratio of medians of roughly 6× against Jinja2 3.1.6
(3.461 s vs 0.581 s median per 5,000-render run) on the same
template and data. The tuning: pre-parsed filters, one growable
output buffer instead of string concatenation per node, borrowed value
lookup with in-place writing for text/integer/boolean output, loop
state as a stack instead of a map allocated per iteration, and locals
pushed/popped in place instead of cloned per iteration.

## Development

```bash
blood check
blood test    # 71 tests, including deterministic parser fuzz
              # and source/output budget caps (fuzz_tests.blood)
cd examples && blood run     # example app
```

Requires Blood 0.0.28+. Blood is pre-alpha; APIs may change with the
language.

## Changelog

See [CHANGELOG.md](CHANGELOG.md). Versions follow semantic versioning;
each release states the Blood toolchain it was tested against.

## License

MIT. Part of [Bloodstack](https://github.com/0xLulzSec/bloodstack) — one
language, one binary, every layer.
