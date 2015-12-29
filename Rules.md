As part of Templar's configuration options, users can define the following:

* preprocessing rules: rules that are applied before compiler rules
* compiler rules: rules that are applied to compile source content (e.g. Markdown to HTML)
* postprocessing rules: rules that are applied after compiler rules

(See [[Config API|Config API]] for more details.)

# templar.api.rules.core

## Rule

These rules are represented by a Python class called `Rule`, found in `templar.api.rules.core`. `Rule`s can be applied to content to transform the text or extract Jinja variables. The `Rule` abstract class defines the following interface:

* `Rule(src=None, dst=None)`: the constructor takes two keyword arguments `src` and `dst`, which are regular expressions (strings only). The `Rule` will only be applied if the source and destination specified by the command line (or the [[Python API|Python API]]) match the `src` and `dst` regular expressions.
* `applies(source_path, destination_path)`: returns True if the given `source_path` and `destination_path` match the `src` and `dst` regular expressions given to the constructor. If `src` is None, the `Rule` will apply to any `source_path` (likewise if `dst` is None).
* `apply(content)`: takes a string of content and applies some procedure on the content. This procedure is up to subclasses to define (in fact, subclasses **must** implement this method), and can be used to return a transformed version of the text.

## SubstitutionRule

`SubstitutionRule` is the most common type of `Rule`. `SubstitutionRule` is also an abstract class and consists of two parts: a regex pattern and a substitution function. The behavior is effectively the same as `re.sub`.

* `SubstitutionRule(src=None, dst=None)`: the constructor is inherited from the Rule class.
* `pattern`: a class variable that is assigned to either a string (representing a regular expression) or a compiled regex object. **Subclasses must override this class variable.**
* `substitute(match)`: a method that takes in a regex match. This behaves the same way that a substitution function for `re.sub` should. **Subclasses must override this method.**
* `applies(source_path, destination_path)`: inherited from the Rule class.
* `apply(content)`: Replaces all matches of `pattern` with the result of calling the `substitute` method.

Example usage:

```python
from templar.api.rules.core import SubstitutionRule
from templar.api.config import ConfigBuilder

class PigLatinRule(SubstitutionRule):
    pattern = r'(\w+)'
    def substitute(self, match):
        word = match.group(1)
        first, rest = word[0], word[1:]
        return rest + first + 'ay'

config = ConfigBuilder().append_postprocess_rules(
    PigLatinRule('\.md', '\.html')
).build()
```

## VariableRule

A `VariableRule` is a special type of `Rule` whose `apply` method takes a string of content and **outputs a dictionary of Jinja variables**. As with `SubstitutionRule`, `VariableRule` is an abstract class.

* `VariableRule(src=None, dst=None)`: the constructor is inherited from the Rule class.
* `extract(content)`: a method that takes a string of content and returns a dictionary mapping variables (strings) to values (objects). These variables will be added to the dictionary of variables defined in your `Config` object. **Subclasses must override this class variable.**

    **Note**: if `extract`'s dictionary contains a variable that already exists in the `Config` object, the value will be replaced with the value in `extract`'s dictionary.
* `applies(source_path, destination_path)`: inherited from the Rule class.
* `apply(content)`: a wrapper around `extract` that performs validation.

Example usage:

```python
from templar.api.rules.core import VariableRule
from templar.api.config import ConfigBuilder

class LineCountRule(VariableRule):
    def extract(self, content):
        line_count = content.count('\n') + 1
        return {'line_count': line_count}

config = ConfigBuilder().append_postprocess_rules(
    LineCountRule()
).build()
```

**Note**: only subclasses of `VariableRule` can have an `apply` method that returns a non-string.

# Compiler rules (templar.api.rules.compiler_rules)

A compiler rule is intended to transform content that is written in some language (e.g. Markdown) and transform it into another language (e.g HTML, LaTeX). These can be added to `Config`s with the method `add_compiler_rules(*rules)`.

Technically, a compiler rule is just a `Rule` object (or one of its subclasses); there's nothing that differentiates it from a preprocessing rule or a postprocessing rule. Rules are split into preprocess, compiler, and postprocess to allow users to categorize and order rules.

## MarkdownToHtmlRule

The `MarkdownToHtml` rule compiles content written in [[Markdown|Markdown]] into HTML.

* `MarkdownToHtmlRule(src='.md', dst='.html')`: the constructor defaults the source to match any file with extension `.md` and the destination to match any file with extension '.html'.
* `applies(source_path, destination_path)`: inherited from the Rule class.
* `apply(content)`: applies Templar's built-in [[Markdown parser|Markdown]].

**Note**: Templar's Markdown parser isn't fully compliant with [Github-flavored Markdown](https://help.github.com/articles/github-flavored-markdown/).

Example usage:

```python
from templar.api.rules.compiler_rules import MarkdownToHtmlRule
from templar.api.config import ConfigBuilder

config = ConfigBuilder().append_compiler_rules(
    MarkdownToHtmlRule()
).build()
```

## Creating your own compiler rules

If you would like to use another Markdown parser, or you would like to compile to-and-from other languages, you can create your own compiler rule:

```python
from templar.api.rules.core import Rule
from templar.api.config import ConfigBuilder
from docutils.core import publish_parts  # ReST publisher.

class RestToHtmlRule(Rule):
    def __init__(self, src=r'\.rst', dst=r'\.html'):  # Defaults to source files ending in .rst
        super().__init__(src, dst)

    def apply(self, content):
        return publish_parts(content, writer_name='html')['html_body']

config = ConfigBuilder().append_compiler_rules(
    RestToHtmlRule()
).build()
```

# Table of contents (templar.api.rules.table_of_contents)

You can generate a table of contents by subclassing `VariableRule`.

Currently, Templar has only one rule for generating table of contents: `HtmlTableOfContents`, found in `templar.api.rules.table_of_contents`. By default, this rule only applies to destination filepaths that end in '.html'.

Example usage:

```python
from templar.api.rules.table_of_contents import HtmlTableOfContents
from templar.api.config import ConfigBuilder

config = ConfigBuilder().append_postprocess_rules(
    HtmlTableOfContents()
).build()
```

Note that you probably want to append `HtmlTableOfContents` at the end of `postprocess_rules`, after all other rules have been applied.

The rule will create a Jinja variable called `table_of_contents`, which is assigned to a string. For example, suppose the content has the following form:

```html
<h1 id='title'>Title</h1>
<h2 id='subsection1'>Subsection 1</h2>
<h2 id='subsection2'>Subsection 2</h2>
<h1 id='epilogue'>Epilogue</h1>
```

The resulting `table_of_contents` will be

```html
<ul>
  <li><a href="title">Title</a></li>
  <ul>
    <li><a href="subsection1">Subsection 1</a></li>
    <li><a href="subsection2">Subsection 2</a></li>
  </ul>
  <li><a href="epilogue">Epilogue</a></li>
</ul>
```