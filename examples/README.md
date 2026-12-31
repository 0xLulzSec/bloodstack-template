# Example

```blood
namespace bloodstack_template

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    let e = Engine.new()
    e.add("base", "<html><title>{% block title %}Default{% endblock %}</title><body>{% block content %}{% endblock %}</body></html>")
    e.add("page", "{% extends \"base\" %}{% block title %}{{ title }}{% endblock %}{% block content %}<h1>{{ title | upper }}</h1><ul>{% for u in users %}<li>{{ loop.index }}. {{ u.name }}{% if u.admin %} (admin){% endif %}</li>{% endfor %}</ul>{% endblock %}")
    let users = Vec.new<Value>()
    let a = Map.new<str, Value>()
    a.insert("name", text("Ana <script>"))
    a.insert("admin", boolean(true))
    users.push(.Map(a))
    let b = Map.new<str, Value>()
    b.insert("name", text("Budi"))
    b.insert("admin", boolean(false))
    users.push(.Map(b))
    let c = ctx()
    c.insert("title", text("Hello"))
    c.insert("users", list(users))
    let r = e.render("page", c)
    let out = match r { .Ok(v) => v, .Err(msg) => "error: ${msg}" }
    std.sys.Stdio.write_out("${out}\n")?
}
```

Run it with `blood run` from this `examples/` directory (the example is its own workspace member; the library package has no entry point).
