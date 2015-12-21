As of December 2015, Templar v2 will be the primary supported version. Version 1.\* will no longer be supported.

Templar began as a collection of several stand-alone scripts that each handled different tasks, such as Markdown parsing, linking, and templating. While these core tasks are still supported in v2, the new version of Templar unifies all functionality into a single command-line interface. To make programmatic use of Templar easier, v2 also supports a simple Python 3 API.

# Command line interface

* **One terminal command**: v1 supported different use cases with different subcommands (`templar markdown`, `templar link`, `templar compile`) with admittedly confusing positional and optional arguments. v2 combines all functionality into a single command called `templar`:
```
# Markdown parsing
templar -c directory/of/config/ markdown -s source.md -d destination.html  # v1
templar -c directory/of/config/file.py -s source.md -d destination.html    # v2