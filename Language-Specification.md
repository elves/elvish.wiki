WIP.

# Control structures

Due to restrictions of the shell syntax, keywords for control structures must appear at the beginning of a command invocation. For instance, in

```sh
if true
  then echo true
  else echo false
fi
```

All the newlines are required (semicolons also works). Note that the above is not a common style; these days it is customary to put `then` on the same line as `if`, and `else` on its own line:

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

# Builtin functions

In function usages, a trailing `?` represents an optional argument.

## Functions that take an optional input argument

Builtin functions like `count` take an optional input argument. This means that if an "input argument" is given, it applies to its elemnts. Otherwise it applies to inputs. For instance:

```
put lorem ipsum | count # 2
count [lorem ipsum] # 2
```

You should not abuse the latter form by writing `count [(...)]`, this is equivalent to `... | count`, which is much clearer. Note that when giving inputs as an argument, it should be contained in a list: `count lorem ipsum` is wrong.

## count

```
count input-list?
```

Count the number of inputs.

## each

```
each f input-list?
```

Calls `f` to all inputs. Examples:

```
range 5 8 | each [x]{ ^ $x 2 } # 25 36 49
each [x]{ put $x[:3] } [lorem ipsum] # lor ips
```