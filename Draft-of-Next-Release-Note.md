Release note for 0.6:

# Notable enhancements

* Two new builtins, `{has,search}-external` have been added. The former is a predicate and the latter outputs the searching result and errors when the external cannot be found.

# Breaking changes

* The `use` builtin now looks for modules under `~/.elvish/lib` instead of `~/.elvish`.