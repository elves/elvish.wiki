This is a draft for the release notes of 0.10. When 0.10 is released, this page will be moved to https://elvish.io/blog/0.10-release-notes.html.

# Breaking changes

* The `$edit:completer` map is now known as `$edit:arg-completer`.

* The keybinding API has been changed (again). Keybindings for different now live in their own subnamespaces. For instance, keybindings for insert mode used to be `edit:binding[insert]` but is now `edit:insert:binding`.

* Module names of some editor modes have also been changed for consistency. The completion mode now uses the `edit:completion` module (used to be `edit:compl`). Location mode: `edit:location`; navigation mode: `edit:navigation`.

# Notable fixes and enhancements

* An experimental custom listing mode (known as "narrow mode" for now) has been introduced and can be started with `edit:-narrow-read`. See eval/narrow.elv for usages of this new mode.

* Interrupting Elvish code with Ctrl-C now works more reliably.

* New `keys`, `has-keys` and `has-values` builtins.

* The daemon now quits automatically when all Elvish sessions are closed.

* A new blackhole variable `$_` has been added.

* Matching algorithm used in completion is now fully customizable using the experimental `$edit:-matcher` API.