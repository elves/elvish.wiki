This is a draft for the release notes of 0.10. When 0.10 is released, this page will be moved to https://elvish.io/blog/0.10-release-notes.html.

# Breaking changes

* The `$edit:completer` map is now known as `$edit:arg-completer`.

* The keybinding API has been changed (again). Keybindings for different now live in their own subnamespaces. For instance, keybindings for insert mode used to be `edit:binding[insert]` but is now `edit:insert:binding`.

* Module names of some editor modes have also been changed for consistency. The completion mode now uses the `edit:completion` module (used to be `edit:compl`). Location mode: `edit:location`; navigation mode: `edit:navigation`.

* The storage now uses BoltDB as the underlying database. A [tool](https://github.com/elves/upgrade-db-for-0.10) is provided for migrating the database.

*   The implicit `$args` variable is gone, as well as its friends: positional variables `$0`, `$1`, ..., and the special `$@` shorthand for `$@args`. Lambdas defined without argument list (`{ some code }`) now behave as if they have an empty argument list. ([#397](https://github.com/elves/elvish/issues/397))

    Old lambdas that rely on `$args` or its friends can be fixed by declaring an explicit rest argument. For instance, `fn ls { e:ls --color=auto $@ }` can now be written as `fn ls [@a]{ e:ls --color=auto $@a }`.

* The signature of the `splits` builtin has been changed. The separator used to be an option `sep` but is now the first argument. For instance, `splits &sep=: a:b:c` should now be written as `splits : a:b:c`.

* Byte output from prompts now preserve newlines. For instance, if you have `edit:prompt = { echo haha }`, you will now have a trailing newline in the prompt, making your command appear on the next line. To fix this, simple replace `echo` with `print`, which does not print a trailing newline. ([#354](https://github.com/elves/elvish/issues/354))

* Support for using backquotes for output capture (e.g. ``echo uname is `uname` ``) has been removed. Use parentheses instead (e.g. `echo uname is (uname)`). Backquotes are repurposed for line continuation: a backquote followed by a newline is equivalent to a space. ([#417](https://github.com/elves/elvish/issues/417))

# Notable fixes and enhancements

* An experimental custom listing mode (known as "narrow mode" for now) has been introduced and can be started with `edit:-narrow-read`. See eval/narrow.elv for example usages of this new mode.

* Thanks to the BoltDB migration, Elvish is now a pure Go project, allowing for fully statically linked executables and easy cross compilation. ([#377](https://github.com/elves/elvish/issues/377))

* It is now possible to define options when declaring lambdas. ([#82](https://github.com/elves/elvish/issues/82))

* Interrupting Elvish code with Ctrl-C now works more reliably.

* New `assoc` builtin.

* New `keys`, `has-keys` and `has-values` builtins ([#432](https://github.com/elves/elvish/issues/432), [#398](https://github.com/elves/elvish/issues/398), [#407](https://github.com/elves/elvish/issues/407)).

* The daemon now quits automatically when all Elvish sessions are closed. ([#419](https://github.com/elves/elvish/issues/419))

* A new blackhole variable `$_` has been added. ([#401](https://github.com/elves/elvish/issues/401))

* Matching algorithm used in completion is now fully customizable using the experimental `$edit:-matcher` API ([#430](https://github.com/elves/elvish/issues/430)). See the [documentation](/ref/edit.html) for details.

* The daemon can now spawned be correctly when Elvish is not installed in `PATH`.

* Elvish no longer quits on SIGQUIT (usually triggered by `Ctrl-\`), matching the behavior of other shells. It still prints a stack trace though, which can be useful for debugging. ([#411](https://github.com/elves/elvish/issues/411))

* Piping value outputs into a command that does not read the value input (e.g. `range 1000 | echo haha`) no longer hangs. ([#389](https://github.com/elves/elvish/issues/389))

* Elvish is now able to complete arguments with variables. For instance, if you have a directory with `a.mp4` and `a.txt`, and variable `$foo` containing `a`, `echo $foo.<Tab>` now works. ([#446](https://github.com/elves/elvish/issues/446))

* A `-compileonly` flag for the Elvish binary is added. It makes Elvish compiles a script (in memory) but does not execute it. It can be used for checking the well-formedness of programs and is useful in editor plugins. ([#458](https://github.com/elves/elvish/issues/458))

* New `replaces` builtin for replacing strings. ([#463](https://github.com/elves/elvish/issues/463))

* New `not-eq` builtin for not-equality.

* New `drop` builtin.