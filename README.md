# bloodstack-template

A Jinja-style template engine in **pure Blood Lang** — the first core package of
[Bloodstack](https://github.com/0xLulzSec/bloodstack), the application layer for
Blood Lang.

Autoescaping HTML by default, layout inheritance, includes, loops, conditionals
and filters. No FFI, no dependencies: one Blood package, one binary.
Templates compile once on `Engine.add` into a node tree with pre-parsed
expressions; rendering walks the tree without re-scanning source.

## Install

```bash
blood pkg add github:0xLulzSec/bloodstack-template@v0.1.0 --name bloodstack_template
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
    c.insert("title", bloodstack_template.text("Bloodstack"))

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

Nested access uses dot paths: `{{ user.name }}`, `{{ items.0 }}`.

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
| `upper` / `lower` / `capitalize` | `{{ name \| upper }}` | `ANA` |
| `length` (aliases `len`, `count`) | `{{ items \| length }}` | `3` |
| `default("none")` | `{{ missing \| default("none") }}` | `none` |
| `join("-")` | `{{ tags \| join("-") }}` | `a-b` |
| `date("%Y-%m-%d")` | `{{ ts \| date("%Y-%m-%d %H:%M:%S") }}` | UTC, unix seconds |
| `raw` / `safe`, `escape` / `e` | | |

Filters chain: `{{ name | lower | capitalize }}`.

### Conditionals

```jinja
{% if user.admin %}admin{% elif user %}member{% else %}guest{% endif %}
{% if a and b %}...{% endif %}
{% if not banned %}...{% endif %}
{% if n > 10 %}big{% endif %}
```

Comparisons: `==`, `!=`, `>`, `<`, `>=`, `<=`. Truthiness: `null`, `false`,
`0`, empty string, empty list and empty map are falsy.

### Loops

```jinja
{% for u in users %}
  {{ loop.index }}. {{ u.name }}{% if loop.last %}!{% endif %}
{% endfor %}
```

`loop.index` (1-based), `loop.index0`, `loop.first`, `loop.last`,
`loop.length`. Loops nest.

### Include and layout inheritance

```jinja
{% include "partials/card" %}

{% extends "base" %}
{% block title %}My page{% endblock %}
{% block content %}...{% endblock %}
```

Blocks not overridden keep the parent content. Inheritance chains work.

### Comments, set, whitespace control

```jinja
{# not rendered #}
{% set total = items | length %}
a  {{- name -}}  b   {# trims surrounding whitespace #}
```

## Errors

Rendering returns `Result<str, str>`: missing template, missing include or
parent, unclosed tag, unknown tag and excessive recursion are errors with a
message, never a panic.

## Development

```bash
blood check
blood test    # 18 tests
blood run     # example app
```

Requires Blood 0.0.28+. Blood is pre-alpha; APIs may change with the language.

## License

MIT. Part of [Bloodstack](https://github.com/0xLulzSec/bloodstack) — one
language, one binary, every layer.
