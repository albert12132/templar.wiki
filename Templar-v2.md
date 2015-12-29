As of December 2015, Templar v2 will be the primary supported version. Version 1.\* will no longer be supported.

Templar began as a collection of several stand-alone scripts that each handled different tasks, such as Markdown parsing, linking, and templating. While these core tasks are still supported in v2, the new version of Templar unifies all functionality into a single command-line interface. To make programmatic use of Templar easier, v2 also supports a simple Python 3 API.

# Interface

## Command-line

v1 supported different use cases with different subcommands (`templar markdown`, `templar link`, `templar compile`) with admittedly confusing positional and optional arguments. v2 combines all functionality into a single command called `templar`:

```bash
# Markdown parsing
templar -c directory/of/config/ markdown -s source.md -d destination.html  # v1
templar -c directory/of/config/file.py -s source.md -d destination.html    # v2

# Linking
templar -c directory/of/config/ link source.md -d destination.html         # v1
templar -c directory/of/config/file.py -s source.md -d destination.html    # v2

# Templating
templar -c directory/of/config/ compile template.html -s source.md -d destination.html     # v1
templar -c directory/of/config/ compile template.html -s source.md -d destination.html -m  # v1, parsing Markdown
templar -c directory/of/config/file.py -s source.md -t template.html -d destination.html   # v2
```

* No more subcommands; just use `templar` directly.
* The `-c` flag takes a relative path to a file, not to a directory. The config file can be named whatever you want. The default path is still `./config.py`
* The `-m` option (Markdown parsing) no longer exists. Instead, you can specify Markdown parsing in the config file.

## Python API

In addition to the command-line utility, Templar now has a Python API for programmatic use. See [[Python API|Python API]] for more details.

# Config

In v1, config files had to be named `config.py`. In v2, you can call config files whatever you want. The config can be specified from the command-line with the `-c` flag, which now takes a path to the file (instead of a path to the directory).

## Config representation

Templar v2 uses a structured `Config` object instead of dictionary:

```python
# v1 config file
regex = r'(\w*)'
def sub_function(match):
    return match.group(1).upper()

configurations = {
    'TEMPLATE_DIRS': [
        # This path needed to contain a directory called "templates"
        'path/to',
        'another/path/to',
    ],
    'VARIABLES': {
        'var1': 'val1',
        'var2': 'val2',
    },
    'SUBSTITUTIONS': [
        (regex, sub_function, has_source('md$'), has_destination('html$')),
    ],
    'TOC_BUILDER': templar.utils.htmlHeaderParser,
}
```

```python
# v2 config file 
class UpperCaseRule(SubstitutionRule):
    pattern = r'(\w*)'
    def substitute(self, match):
        return match.group(1).upper()

config = ConfigBuilder().add_template_dirs(
    # The 'templates' folder is specified explicitly.
    'path/to/templates',
    'another/path/to/templates',
    # Templates no longer need to be placed in a directory called 'templates'
    'some/other/directory'
).add_variables({
    'var1': 'val1',
    'var2': 'val2',
}).append_compiler_rules(
    MarkdownToHtmlRule(),
).append_postprocess_rules(
    UpperCaseRule(src='md$', dst='html$'),
    HtmlTableOfContents(),
).build()
```

* v1 required config files to contain a variable called `configurations`. In v2, the variable is still required, but is instead called `config`.
* A configuration is a now represented by a `Config` object. In the example above, a `ConfigBuilder` is used to build a `Config` object. See [[Config API|Config API]] for more details.
* Template directories no longer need to be named 'templates'.
* Markdown parsing is no longer specified on the command-line, and is instead specified in the config file (e.g. `MarkdownToHtmlRule`. See [[Config API|Config API]] for more details.
* Substitutions are also structured in v2 in the form of `Rule` objects. See the "Substitutions" section below.
* The table of contents processor is no longer a special field; instead, it is treated as an ordinary `Rule` (a `HtmlTableOfContents` object, to be exact). See [[Config API|Config API]] for more details.

## Substitutions

In v1, a "substitution" was defined as a tuple of `(regex, substitution_function, *conditions)`. In v2, a substitution is defined as a `SubstitutionRule` object (this allows namespacing of substitutions and hopefully avoids clutter in a config file). To create a user-defined substitution, create a subclass of `SubstitutionRule` and implement the `pattern` class variable and the `substitute` method.

```python
# v1 substitution
regex = r'(\w*)'
def sub_function(match):
    return match.group(1).upper()

configurations = {
    'SUBSTITUTIONS': [
        (regex, sub_function, has_source('md$'), has_destination('html$')),
    ],
}
```

```python
# v2 substitution
class UpperCaseRule(SubstitutionRule):
    pattern = r'(\w*)'
    def substitute(self, match):
        return match.group(1).upper()

config = ConfigBuilder().append_postprocess_rules(
    UpperCaseRule(src='md$', dst='html$')
).build()
```

In v1, conditions are specified in the substitution tuple (e.g. `has_source(...)` and `has_destination(...)`). From experience, conditions were almost always specified based on the source and destination file paths. As a result, in v2, conditions can only be specified based on source and destination file paths. This is done by passing in the filepaths to the constructor of the `Rule` (e.g. `UpperCaseRule(src=..., dst=...)`).

## Config chaining

In v1, Templar performed automatic config chaining by searching for `config.py` files in every directory between Templar's installation directory and the target config's directory. The dictionaries in the found `config.py` files were merged together.

Templar v2 gives the user full control over config chaining; automatic config chaining is no longer done. You can use Python's import statements to import configs from other files (which can be located wherever you want). To help with this new structure, the `ConfigBuilder` allows you to build `Config`s incrementally by using the [builder pattern](https://en.wikipedia.org/wiki/Builder_pattern).

# Templating

One of the biggest changes in v2 is the use of [Jinja2](http://jinja.pocoo.org/docs/dev/templates/). Both Jinja and Templar v1's templating language were inspired by Django, so the transition to Jinja should be relatively straightforward.

* Template block tags now need to be closed: `{% block name %}{% endblock name %}` instead of `{% block name %}`
* Inheritance tags require a quote around the superclass filename: `{% extends "base.html" %}` instead of `{% extends base.html %}`
* Subclass blocks use `{ }` instead of `< >`, and the closing tag must say `endblock`: `{% block name %}...{% endblock name %}` instead of `<% block name %>...<% block name %>`
* Template block names must be valid Python identifiers (i.e. of the form `[a-zA-Z1-9_]+`). Note that blocks defined in **source files** do **not** need to meet this requirement (see "Specifying blocks from source" below).
* Template expressions can no longer contain arbitrary Python. The limitations are described in [Jinja's documentation](http://jinja.pocoo.org/docs/dev/templates/#expressions).
* Variable names must now be valid Python identifiers: `{{ my_variable }}` instead of `{{ my variable }}`
* `if` statements don't need `{{ }}` inside: `{% if x == 5 %}...{% endif %}` instead of `{% if {{ x == 5 }} %}...{% endif %}`. See [Jinja's documentation](http://jinja.pocoo.org/docs/dev/templates/#if).
* `for` loops don't need `{{ }}` inside: `{% for x in sequence %}...{% endfor %}` instead of `{% for {{ x }} in {{ sequence }} %}...{% endfor %}`. See [Jinja's documentation](http://jinja.pocoo.org/docs/dev/templates/#for).
* The table of contents variable has changed: `{{ table_of_contents }}` instead of `{{ table-of-contents }}`

In addition to these changes, Jinja offers a plethora of powerful features, such as the use of `super()`, built-in filters and tests, and macros. See the [documentation](http://jinja.pocoo.org/docs/dev/templates/) for more details.

## Specifying blocks from source

While template blocks in Jinja must be valid Python identifiers, blocks **defined in source files** do not. For example, the following block names are okay:

```
<block my block>
</block my block>

<block my-block>
</block my-block>
```

In a Jinja template, blocks defined in the source are all placed in a dictionary called `blocks`:

```jinja
{{ blocks['my block'] }}
{{ blocks['my-block'] }}
```

# Things that stayed the same

* Markdown syntax.
* Syntax for blocks (`<block ...>`) and includes (`<include ...>`) in source files.
* Syntax for defining variables in the source (`~ variable: value`).
