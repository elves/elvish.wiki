Release note for 0.6:

# Breaking changes

* The default database file is now `~/.elvish/.db` instead of `~/.elvish/db`.

* The `-db` command line option has been removed. Use `-workspace` to specify an alternative path for the workspace; the database will always be a file named `.db` under it.