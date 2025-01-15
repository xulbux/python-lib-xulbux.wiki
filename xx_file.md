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

### `make_path()`

Generates the path to a file in the CWD, the base-dir, or predefined directories.<br>
**Params:**
- <code>file: *str*</code> the name of the file with file extension
- <code>search_in: *str* | list[*str*] = None</code> one or multiple directories where the file will be searched in
- <code>prefer_base_dir: *bool* = True</code> whether to use the base-dir or the CWD to extend the file path if the file was not found
- <code>correct_paths: *bool* = False</code> whether to correct typos in the `search_in` directory/directories

**Returns:** the extended/generated absolute file path
