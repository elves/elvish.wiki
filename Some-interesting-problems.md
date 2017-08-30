# Syntax

* Examining a variable's value is more verbose than other REPLs. You have to use an explicit `put`, e.g. `put $v` instead of `$v`.

* The syntax for lambda is highly whitespace-sensitive. In `[a b c]{ some code }`, there must be **no space** between `]{`. And in `{ some code },`, there must be **some** space after `{`.

* When seeing incomplete user code, e.g. `put [a b`, it is not known whether `[a b` is a list or the argument list of a lambda.

* The syntax for appending to a list is awkward (`li = [$@li ...]`, or `@li = $@li ...`).

* The syntax for retrieving the underlying variable for functions is awkward (`$&f`, or `$ns:&f` when in a namespace).

# Semantics

*   Setting special variables like `$paths` can violate this simply relationship between assignment and equality:

    ```sh
    paths = $x
    eq $paths $x # not necessarily hold
    ````

*   Associng structs with new keys does not work. How should this be designed? In general, what is the correct place to constrain the types of elements in a container - in the variable or in the value?