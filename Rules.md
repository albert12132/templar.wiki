# Rules

As part of Templar's configuration options, users can define the following:

* preprocessing rules: rules that are applied before compiler rules
* compiler rules: rules that are applied to compile source content (e.g. Markdown to HTML)
* postprocessing rules: rules that are applied after compiler rules

(See [[Config API|Config API]] for more details.)

## templar.api.rules.core.Rule

These rules are represented by a Python class called `Rule`, found in `templar.api.rules.core`. `Rule`s can be applied to content to transform the text or extract Jinja variables. The `Rule` abstract class defines the following interface:

* `Rule(src=None, dst=None)`: the constructor takes two keyword arguments `src` and `dst`, which are regular expressions (strings only). The `Rule` will only be applied if the source and destination specified by the command line (or the [[Python API|Python API]]) match the `src` and `dst` regular expressions.
* `applies(source_path, destination_path)`: returns True if the given `source_path` and `destination_path` match the `src` and `dst` regular expressions given to the constructor. If `src` is None, the `Rule` will apply to any `source_path` (likewise if `dst` is None).
* `apply(content)`: takes a string of content and applies some procedure on the content. This procedure is up to subclasses to define (in fact, subclasses **must** implement this method), and can be used to return a transformed version of the text.

## templar.api.rules.core.SubstitutionRule

`SubstitutionRule` is the most common type of `Rule`. `SubstitutionRule` is also an abstract class and consists of two parts: a regex pattern and a substitution function. The behavior is effectively the same as `re.sub`.

* `SubstitutionRule(src=None, dst=None)`: the constructor is inherited from the Rule class.
* `pattern`: a class variable that is assigned to either a string (representing a regular expression) or a compiled regex object. **Subclasses must override this class variable.**
* `substitute(match)`: a method that takes in a regex match. This behaves the same way that a substitution function for `re.sub` should. **Subclasses must override this method.**
* `applies(source_path, destination_path)`: inherited from the Rule class.
* `apply(content)`: Replaces all matches of `pattern` with the result of calling the `substitute` method.

Example usage:

```
from templar.api.rules.core import SubstitutionRule
from templar.api.config import ConfigBuilder

class UpperCaseRule(SubstitutionRule):
    pattern = r'(\w+)'
    def substitute(self, match):
        return match.group(1).upper()

config = ConfigBuilder().append_postprocess_rules(
    UpperCaseRule('\.md', '\.html')
).build()
```

## templar.api.rules.core.VariableRule

