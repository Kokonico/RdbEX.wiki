> for versions 0.2.x

# `rdbex.set()`

the `set` command allows you to set a key in the Replit database.

for example, to set a key called "key" to "value", use the command `rdbex.set("key", "value")`.

to put the key within a folder path (such as `folderA|FolderB|`), use `rdbex.set("key", "value", "folderA|folderB")`
<br>
# `rdbex.delete()`

the `delete` command works exactly like the `set` command, but deletes keys instead of creating them.

for example, to delete a key named "key", use the command `rdbex.delete("key")`.

to delete a key within a folder path (such as `folderA|FolderB|key`), use `rdbex.delete("key", "folderA|folderB")`
<br>
# `rdbex.read()`

the `read` command allows you to read a key in the Replit database.

for example, we want to read "key" within "folderA|", to do this, we would run the command `rdbex.read("key", "folderA")`
optionally, if the key is in the root folder, we can just put `rdbex.read("key")`
<br>
# `rdbex.drop()`

the `drop` command lets us drop/delete all keys within a folder, it is recursive & will delete everything no matter how many folders it's within. 

by default, it will delete everything under the `root` directory. if we have two folders, `folderA|` and `folderB|`, but we only want to delete `folderB|`, we would use the command `rdbex.drop("folderB")`. `folderB|` and everything under it will be deleted, but `folderA|` will stay intact.
<br>

# `rdbex.db_list()`

the `db_list` command returns a list of all keys within a path.

for example, if we had keys 1 through 5 in folderA and 6 though 10 in folderB...

running `rdbex.db_list()` would return `['folderA|1', 'folderA|2', 'folderA|3', 'folderA|4', 'folderA|5', 'folderB|6', 'folderB|7', 'folderB|8', 'folderB|9', 'folderB|10']`

running `rdbex.db_list("folderA")` would return `['1', '2', '3', '4', '5']`

if we wanted to sort by directories, we could use `rdbex.db_list("|", True)`.

this will sort by directories instead of keys, and will search in the root directory.

with out previous example, this will return `['folderA|', 'folderB|']`.

(if you have a key in the root directory, it won't contain the "|" at the end of the name.

notice that the values that db_list returns do not contain the "|" character at the beginning, this is because a variable called `removeprefix` is set to true automatically.

to set this variable to false in your command, use `rdbex.db_list("|", False, False)`

the first value is the path, the second value is if you want to sort by directories, the third value is if you want to remove the names of directories above where you are searching.

using this command with the previous example would return `['|folderA|1', '|folderA|2', '|folderA|3', '|folderA|4', '|folderA|5', '|folderB|6', '|folderB|7', '|folderB|8', '|folderB|9', '|folderB|10']` as you are searching under `root`.

if you used the command `rdbex.db_list("folderA", False, False)`, it would return ['|folderA|1', '|folderA|2', '|folderA|3', '|folderA|4', '|folderA|5']

# `rdbex.reference()`

the `rdbex.reference()` is a command used for value sharing.

it has two modes.

`ENV` and `FROM`

## `ENV`

`ENV` creates a reference string for an environment variable.

for example, to reference an environment variable named "api_token", you would use `rdbex.reference("ENV", "api_token")`

if you want to set "key" to the "api_token" environment variable from before, you would use the command `rdbex.set("key", rdbex.reference("ENV", "api_token"))`

## `FROM`

`FROM` creates a reference string from a different key's value.

for example, if you have KeyA, and KeyB, and you want KeyB to always equal KeyA. you would use the command `rdbex.set("KeyB", rdbex.reference("FROM", "KeyA"))`, no matter what KeyA is or if it gets changed, KeyB will be the same.

if you want to reference "key" from within "FolderA", you would use `rdbex.reference("FROM", "key", "FolderA")`, by default, this is the root directory.

