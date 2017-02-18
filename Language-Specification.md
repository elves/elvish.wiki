This specification is incomplete.

Whenever you ask me a question, I will explain to you, and then here (more formally). So to have more spec, ask me more questions!

# Literal syntax

## String

* Everything inside **single quotes** represent themselves. For instance, `'*\'` evaluates to `*\`. To write a single quote, double it: `'it''s'` evaluates to `it's`.

* Within **double quotes**, there are **C-like** escape sequences starting with `\`. For instance, `"\n"` evaluates to a newline; `"\\"` evaluates to a backslash; `"\*"` is a syntax error because stars do not need escaping in double quotes.

  There is no interpolation in double quotes. For instance, `"$USER"` evaluates to the string `$USER`.

## List

## Map

## Function

# Wildcards

We will use this directory tree in examples:

```
.x.conf
a.cc
ax.conf
foo.cc
d/
|__ .x.conf
|__ ax.conf
|__ y.cc
.d2/
|__ .x.conf
|__ ax.conf
```

Elvish supports the following wildcards:

* `?` matches one arbitrary character, e.g. `?.cc` matches `a.cc`;

* `*` matches any number of arbitrary characters except `/`, e.g. `*.cc` matches `a.cc` and `foo.cc`;

* `**` matches any number of arbitrary characters, e.g. `**.cc` matches `a.cc`, `foo.cc` and `b/y.cc`.

By default:

* None of them matches `.` at the beginning of filenames, e.g. `?x.conf` does not match `.x.conf`, `d/*.conf` does not match `d/.x.conf` and neither does `**.conf` match `d/.x.conf`.

* When there is no match, an error is thrown.

Both behaviors can be changed by a modifier.

## Modifiers

Wildcards can be **modified** by indexing, e.g. `*[mod1 mod2]`. Possible modifiers are:

* `match-hidden` tells the wildcard to match `.` at the beginning of filenames, e.g. `*[all].conf` matches `.x.conf` and `ax.conf`.

  It only changes the wildcard it immediately follows. For instance, `*[all]/*.conf` matches `d/ax.conf` and `.d2/ax.conf`, but neither `d/.x.conf` nor `.d2/.x.conf`.

* Character matchers restrict the characters to match:

  * Character sets, like `set:aeoiu`;

  * Character ranges like `range:a-z` (including `z`) or `range:a~z` (excluding `z`);

  * Character classes: `control`, `digit`, `graphic`, `letter`, `lower`, `mark`, `number`, `print`, `punct`, `space`, `symbol`, `title`, and `upper`. See the Is* functions [here](https://godoc.org/unicode) for their definitions.

  If you have multiple matchers, they are OR'ed.

  Matchers do not match `.` at the beginning of filenames even if they do match `.`; use `match-hidden` explicitly. Nor does `?` or `*` matches `/`.

* `nomatch-ok` tells elvish not to fail when there is no match for the wildcard pattern. For instance, `put bad*` will be an error, but `put bad*[nomatch-ok]` does exactly nothing.

  When there are multiple wildcards in the entire pattern, like `*/*.cpp`, you can add `[nomatch-ok]` to any of the wildcards, and the effect is the same.

# Assignment

There are two forms for assignment:

* The compact form: `x=1`.

  * There shall be no space around `=`.

  * You can have multiple variables on the left hand, like `{x y}=(put 1 2)`.

  * You can also have multiple assignments in one command, like `x=1 y=2 {foo bar}=(put lorem ipsum)`. 

* The spacey form: `x = 1`.

  * Spaces are required before *and* after `=`.

  * Both sides around `=` can have multiple items, as in `x y = 1 2`.

When another command follows the compact form, the assignments are undone after the command is executed. This is called **temporary assignment**. The exact meaning of "undoing an assignment" is:

* If a variable existed before, it reverts to its old value;

* If not, its value becomes the empty string.

The spacey form never functions as temporary assignments.

Examples:

```sh
~> x=1 # compact assignment
~> y = 2 # spacey assignment
~> x=foo put $x # temporary assignment
▶ foo
~> put $x # value of $x reverted
▶ 1
~> z=bar put $z # temporary assignment, $z did not exist
▶ bar
~> put $z # value of $z is now the empty string
▶ ''
```

Note that in `x=foo put $x`, when `put $x` executes `$x` already has the new value. This is not true for bash or zsh:

```sh
bash-4.4$ x=1
bash-4.4$ x=2 echo $x
1
```

## Mixing both forms

If you put a compact assignment before a spacey one, the former is a temporary assignment:

```sh
~> x=1
~> x=100 y = (+ 133 $x)
~> put $x $y
▶ 1
▶ 233
```

## Rest variable

If you don't know how many values the right-hand side has, you can capture them in a **rest variable**:

```
~> a b c @d = (range 10)
~> put $a $b $c $d
▶ 0
▶ 1
▶ 2
▶ [3 4 5 6 7 8 9]
```

The rest variable must come last.

# Control structures

This section is not yet updated for the new syntax for control structures.

Due to restrictions of the shell syntax, keywords for control structures must appear at the beginning of a command invocation. For instance, in

```sh
if true
then echo true
else echo false
fi
```

All the newlines are required (semicolons also work).

Also note that the following style is more common now:

```sh
if true; then
  echo true
else
  echo false
fi
```

## if

## while

## for

## try

Syntax:

```
try <try-chunk>
[except [except-varname]; <except-chunk>]
[else <else-chunk>]
[finally <finally-chunk>]
tried
```

Note that there must be a semicolon or newline before `except-chunk`.

This control structure always executes `try-chunk` first. If `except` is present and an exception occurs in `try-chunk`, it is caught and stored in `except-varname`, and `except-chunk` is executed. If no exception occurs and `else` is present, `else-chunk` is executed. In all cases, `finally-chunk` is executed. If the exception was not caught (i.e. `except` is not present), it is propagated after the execution of `finally-chunk`.

Exceptions thrown in chunks other than `try-chunk` are not caught. If an exception was thrown and `finally-chunk` throws another exception, the former is overriden.

Examples:

1. `try fail bad; tried` throws `bad`; it is equivalent to a plain `fail bad`.

2. `try fail bad; except e; echo $e; tried` prints out an exception constructed from `haha` (the format is subject to change in future).

3. `try true; else echo well; tried` prints out `well`.

4. `try fail bad; finally echo final; tried` prints out `final` and then throws `bad`.

5. `try echo good; finally echo final; tried` prints out `good` and `final`.

6. `try fail bad; except e; fail worse; tried` throws `worse`.

6. `try fail bad; except e; fail worse; finally fail worst; tried` throws `worst`.

## begin

# Modules

To have reusable modules, put them under `~/.elvish/lib`. To load them, use `use`. Modules are executed in its own namespace. Example:

```sh
~> cat ~/.elvish/lib/a.elv
echo "mod a loading"
fn f {
  echo "f from mod a"
}
~> use a
mod a loading
~> a:f
f from mod a
```

Muti-level modules are also supported. For instance, `~/.elvish/a/b.elv` is the source file for module `a:b`.

# Builtin functions

In function usages, a trailing `?` represents an optional argument.

## Some functions can take input from either pipe or argument

Some builtin functions like `count` and `each` can take input in two ways:

1. From pipe:

    ```sh
    ~> put lorem ipsum | count
    2
    ~> put 10 100 | each { + 1 $0 }
    ▶ 11
    ▶ 101
    ```

    Byte pipes are also possible; one line becomes one input:

    ```sh
    ~> echo "a\nb\nc" | count
    ▶ 3
    ```

1. From argument:

    ```sh
    ~> count [lorem ipsum]
    2
    ~> each { + 1 $0 } [10 100]
    ▶ 11
    ▶ 101
    ```

    Strings, and in future, other sequence types are also possible:

    ```sh
    ~> count lorem
    ▶ 5
    ```

You should prefer the first form, unless using it requires explicit `put` commands. Avoid `count [(some-command)]` or `each some-func [(some-command)]`; they are, most of the time, equivalent to `some-command | count` or `some-command | each some-func`.

Such commands can be recognized in their specifications in that they take a trailing optional input list, written as `input-list?`.

**Rationale**. An alternative way to design this is to make (say) `count` take an arbitrary number of arguments, and count its arguments; when there is 0 argument, count inputs. However, this leads to problems in code like `count *`; the intention is clearly to count the number of files in the current directory, but when the current directory is empty, `count` will wait for inputs. Hence it is required to put the input in a list: `count [*]` unambiguously supplies input in the argument, even if there is no file.

## constantly

```
constantly a b c ...
```

Takes any number of arguments `a b c ...`, and outputs a function. The function takes no arguments and outputs `a b c ...` when called. Examples:

```
~> f=(constantly a b c)
~> $f
▶ a
▶ b
▶ c
```

Etymology: Clojure.

## count

```
count input-list?
```

Count the number of inputs.

Examples:

```
~> count lorem
▶ 5
~> count [lorem ipsum]
▶ 2
~> range 100 | count
▶ 100
~> seq 100 | count
▶ 100
```

Etymology: English.

## each

```
each f input-list?
```

Calls `f` on all inputs. Examples:

```sh
~> range 5 8 | each [x]{ ^ $x 2 }
▶ 25
▶ 36
▶ 49
~> each [x]{ put $x[:3] } [lorem ipsum]
▶ lor
▶ ips
```

Etymology: Various functional programming languages.

## echo

```
echo x y z ...
```

Print all arguments and a newline. Arguments are separated by a space when printed.

Examples:

```sh
~> echo Hello   elvish
Hello elvish
~> echo "Hello   elvish"
Hello   elvish
```

Notes: The `echo` builtin does not treat `-e` or `-n` specially. For instance, `echo -n` just prints `-n`. Use double-quoted strings to print special characters, and `print` to not have a newline.

Etymology: sh.

## print

Like `echo`, just without the newline.

Etymology: Perl and zsh.