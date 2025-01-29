# `File`
This class includes methods to work with files and file paths.<br>

<br>

### `rename_extension()`

This method will rename the extension of the given file.<br>
**Params:**
- <code>file: *str*</code> the path to the file
- <code>new_extension: *str*</code> the new extension of the file
- <code>camel_case_filename: *bool* = False</code> whether to additionally make the filename CamelCase

**Returns:** *no return value*

<br>

### `create()`

This method will create a file with ot without content.<br>
**Params:**
- <code>file: *str*</code> the path for the new file with file extension
- <code>content: *str* = ""</code> the content of the created file
- <code>force: *bool* = False</code> whether to overwrite the file if it already exists

**Returns:** the full filepath of the newly created file

<br>

### `extend_or_make_path()`

Tries to find the file and extend the path to be absolute and if the file was not found:<br>
Generate the absolute path to the file in the CWD or the running program's base-directory.<br>
**Params:**
- <code>file: *str*</code> the name of the file with file extension
- <code>search_in: *str* | list[*str*] = None</code> one or multiple paths where the file will be searched in if it's not found in predefined directories
- <code>prefer_base_dir: *bool* = True</code> whether to use the base-dir or the CWD to extend the file path if the file was not found anywhere
- <code>correct_paths: *bool* = False</code> whether to correct typos in the `search_in` path/s

**Returns:** the extended/generated absolute file path
