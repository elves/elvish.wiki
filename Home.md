This is a temporary home for elvish snippets. One-liners can go in this page directly. More complex scripts should be links.

# Setting window title in tmux

Tmux users will notice that the window title is always "elvish", even if you are executing another program. Use the following to set window titles automatically:

```sh
fn set-title { print "\ek"$0"\e\\" }
le:before-readline=[ { set-title elvish > /dev/tty } ]
le:after-readline=[ { set-title $0 } ]
```