* Startup file is `~/.elvish/rc.elv`.

* The line editor is modal, and starts in insert mode by default. `^N` triggers navigation mode, `Tab` triggers completion. The insert mode is emacs-like. See `defaultBindings` in [edit/bind.go](https://github.com/elves/elvish/blob/master/edit/bind.go) for the default binding table (sorry).

* Use `le:binding[mode][key]=function` to add a keybinding. `mode` is one of `insert`, `command`, `navigation` or `completion`. `key` looks like `Ctrl-Left`. `function` is either the name of a builtin (see `builtins` in [edit/builtins.go](https://github.com/elves/elvish/blob/master/edit/builtins.go); read "dot" as "cursor"), or an elvish function. For instance, to make `Ctrl-L` move the cursor to the right, use `le:binding[insert][Ctrl-L]=move-dot-right`. To make it clear the screen, use `le:binding[insert][Ctrl-L]={ clear > /dev/tty }`.

* Define functions using `fn name { body }`. The space after the opening brace is required. Use `$@` to refer to the argument list. For instance, `fn l { ls --color=auto $@ }` is like `alias l='ls --color=auto'` in bash/zsh. `alias` may eventually be supported to save some typing.

* Use `` `commands` `` or `(commands)` for command substitution. Results from external commands are split on newlines only. [#94](https://github.com/elves/elvish/issues/94) tracks the support for splitting on whitespace.

* Command redirection and piping work like your old shell.

* There is builtin support for JSON data. This function shows the body of an elvish issue:

 ```
fn issue [x]{ echo `curl -s https://api.github.com/repos/elves/elvish/issues/$x | from-json`[body] }
```

* There is a builtin directory history list. Use `dirs` to show all directories you have visited. `jump substring` jumps to the directory containing `substring` with the highest score.