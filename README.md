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
blood pkg add github:0xLulzSec/bloodstack-template@v0.2.0 --name bloodstack_template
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

Filters chain: `{{ headline | slugify | upper }}`.

Notes:

- `truncate` cuts at a word boundary and, like Jinja, leaves strings up
  to 5 characters over the limit whole.
- `urlencode` percent-encodes everything except unreserved characters
  and `/`.
- `json` output is marked safe; `<`, `>`, `&` and `'` inside strings are
  written as `\u003c`-style escapes, so it is safe to embed in a page.
- `slugify` is ASCII: letters fold to lowercase, runs of anything else
  become one `-`, and edge dashes are dropped.
- `number` groups thousands with commas and rounds to the given number
  of decimals (0 by default, at most 6).

### Conditionals

```jinja
{% if user.admin %}admin{% elif user %}member{% else %}guest{% endif %}
{% if a and b %}...{% endif %}
{% if not banned %}...{% endif %}
{% if n > 10 %}big{% endif %}
```

Comparisons: `==`, `!=`, `>`, `<`, `>=`, `<=`. Truthiness: `null`,
`false`, `0`, empty string, empty list and empty map are falsy.

### Loops

```jinja
{% for u in users %}
  {{ loop.index }}. {{ u.name }}{% if loop.last %}!{% endif %}
{% endfor %}
```

`loop.index` (1-based), `loop.index0`, `loop.revindex`, `loop.revindex0`,
`loop.first`, `loop.last`, `loop.length`. Loops nest, the inner `loop`
shadows the outer one, and the loop variable does not leak after
`{% endfor %}`.

### Macros

```jinja
{% macro card(title, body="-") %}
  <article><h2>{{ title }}</h2><p>{{ body }}</p></article>
{% endmacro %}

{{ card("Hello") }}
{{ card("Hello", body=page.body) }}
```

- Arguments are positional or keyword (`name=value`); defaults are
  evaluated in the caller's scope.
- A macro sees the render context and its own arguments, not the
  caller's local variables. Values inside the body are escaped as they
  render, so the call result is safe to output; filters can still apply
  to the whole result: `{{ card("Hello") | upper }}`.
- Macros can call other macros. An unknown macro, an unknown keyword
  argument, too many positional arguments, and runaway recursion are
  render errors, never a panic.
- Macros defined at the top level of a child template are available
  inside its blocks.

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

Blocks not overridden keep the parent content. Inheritance chains work.

### Comments, set, raw, filter blocks

```jinja
{# not rendered #}
{% set total = items | length %}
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
parent or macro, an unclosed tag, an unknown tag, a bad macro call and
excessive recursion are errors with a message, never a panic.

## Benchmark

Cached render of one page template — a heading with `upper`, a 20-item
loop with `loop.index`, a conditional and two escaped fields per item,
and a footer — 5,000 renders per run, 9 paired rounds alternating order
on a shared, heavily loaded 4-core VM (load average ~18), so treat the
absolute numbers as noisy and the paired ratio as the signal. Every
engine produced byte-identical output (6,400,000 bytes per run).

| Engine | Median | Min |
|---|---|---|
| This package, before this tuning pass | 1.125 s | 0.681 s |
| This package, current | 0.581 s | 0.206 s |
| Jinja2 3.1.6 (Python, autoescape on, compiled template) | 3.461 s | 2.170 s |

That is roughly 1.9× faster than the previous cached-render path
(median paired ratio 0.45) and roughly 6× faster than Jinja2 on the
same template and data. The tuning: pre-parsed filters, one growable
output buffer instead of string concatenation per node, borrowed value
lookup with in-place writing for text/integer/boolean output, loop
state as a stack instead of a map allocated per iteration, and locals
pushed/popped in place instead of cloned per iteration.

## Development

```bash
blood check
blood test    # 46 tests
blood run     # example app
```

Requires Blood 0.0.28+. Blood is pre-alpha; APIs may change with the
language.

## Changelog

See [CHANGELOG.md](CHANGELOG.md). Versions follow semantic versioning;
each release states the Blood toolchain it was tested against.

## License

MIT. Part of [Bloodstack](https://github.com/0xLulzSec/bloodstack) — one
language, one binary, every layer.
