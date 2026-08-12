# `File`

This class includes methods to work with files and file paths.

<br>

### `rename_extension()`

This method will rename the extension of the given file.<br>
**Params:**
-   <code>file: *str*</code> the path to the file
-   <code>new_extension: *str*</code> the new extension of the file
-   <code>full_extension: *bool* = False</code> whether to rename the full extension (*e.g.* `.tar.gz`) or just the last part (*e.g.* `.gz`)
-   <code>camel_case_filename: *bool* = False</code> whether to additionally make the filename CamelCase

**Returns:** *no return value*

<br>

### `create()`

This method will create a file with ot without content.<br>
**Params:**
-   <code>file: *str*</code> the path for the new file with file extension
-   <code>content: *str* = ""</code> the content of the created file
-   <code>force: *bool* = False</code> whether to overwrite the file if it already exists

**Returns:** the full filepath of the newly created file<br>
**Raises:**
-   `FileExistsError` if a file already with the same filename already exists (*and* `force` *is false*)
-   `SameContentFileExistsError` if a file with the same filename and same content already exists (*and* `force` *is false*)
