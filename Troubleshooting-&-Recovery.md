sometimes, things don't go right with rdbex, this page attempts to help fix that.

# Errors

## `critical damage to rdbex detected.`

When importing rdbex, you may get an ImportError saying `critical damage to rdbex detected. a repair has been ran, please restart. if the error persists, use "from rdbex import recovery" and run recovery.rebuild() to attempt to fix the issue`

This happens because the hidden `>>rdbexmeta` key does not exist or has incomplete values.

When you get this error, it attempts to repair itself.
The first thing you should do is rerun the code.

if it (or any crashe) persists, you may need to run a rebuild.

## `the package has been installed incorrectly and/or has been corrupted`

this ImportError happens because a file that RdbEX depends on doesn't exist.
the best way to fix this error is to uninstall and reinstall the package.

# Recovery

RdbEX has some built in tools for database recovery.

to start repairing without getting the ImportError, run `from rdbex import recovery`

recovery has 2 commands

## recovery.repair()

repairing will attempt to repair the RdbEX metadata without overwriting any custom configuration.

sometimes, however, this can't fix everything.

## recovery.rebuild()

rebuilding will remake all the metadata for the Replit db, regardless of existence.

it *WILL* override all user set configuration. ***proceed with caution***


