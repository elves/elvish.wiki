This is a temporary home for elvish snippets. One-liners can go in this page directly. More complex scripts should be links.

# Setting title of terminal window

Use the following to the window title of terminal window automatically:

```sh
fn set-title { print "\e]2;"$0"\e\\" }
le:before-readline=[ { set-title elvish > /dev/tty } ]
le:after-readline=[ { set-title (echo $0 | sed 's/[ \t].*//') } ]
```

Note that in tmux, this will set the pane title instead of window name, which is not shown by default. To show the pane title, add the following to your `.tmux.conf`:

```tmux
setw -g window-status-format "#I:#T#F"
setw -g window-status-current-format "#I:#T#F"
```