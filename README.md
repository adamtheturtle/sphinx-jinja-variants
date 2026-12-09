[![Build Status](https://github.com/adamtheturtle/sphinx-jinja-variants/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/adamtheturtle/sphinx-jinja-variants/actions) [![PyPI](https://badge.fury.io/py/sphinx-jinja-variants.svg)](https://badge.fury.io/py/sphinx-jinja-variants)

# sphinx-jinja-variants

Render Sphinx compositions with temporary Jinja bindings and a prepared RST source.

```console
$ pip install sphinx-jinja-variants
```

Use `render_source_variant` from a custom Sphinx directive.
It inherits the selected context's existing values, prepares the source once for standard `include-section` directives, runs your rendering callback, and restores the original bindings.
Your code chooses variants, content preparation, validation, and presentation.

See the [Python API](https://github.com/adamtheturtle/sphinx-jinja-variants/blob/main/API.rst) and the [platform example](https://github.com/adamtheturtle/sphinx-jinja-variants/tree/main/sample/source).
To contribute, see the [contributor guide](https://github.com/adamtheturtle/sphinx-jinja-variants/blob/main/CONTRIBUTING.rst).
