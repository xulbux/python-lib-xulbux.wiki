# Json

<br>

### `read()`

This method will replace all special space characters with normal spaces.<br>
**Params:**
- <code>json_file: *str*</code> the path to the json file
- <code>comment_start: *str* = ">>"</code> the start of a [custom json comment](#xxx)
- <code>comment_end: *str* = "<<"</code> the end of a [custom json comment](#xxx)
- <code>return_original: *bool* = False</code> whether to also return the original data, including comments

**Returns:** the JSON data as a dictionary or a tuple with the processed data and the original data

<br>

### `create()`

This method will create a nicely formatted JSON file from a dictionary.<br>
**Params:**
- <code>json_file: *str*</code> the file name or path, with or without file extension
- <code>data: *dict*</code> the data to be written to the file
- <code>indent: *int* = 2</code> the amount of spaces to use for indentation
- <code>compactness: *int* = 1</code> how compact the data should be formatted (*see* [`Data.to_str()`](https://github.com/XulbuX/PythonLibraryXulbuX/wiki/xx_data#to_str))
- <code>force: *bool* = False</code> whether to overwrite the file if it already exists

**Returns:** the absolute path of the created file

<br>

### `update()`

Update single/multiple values inside JSON files, without needing to know the rest of the data.<br>
**Params:**
- <code>json_file: *str*</code> the path to the json file
- <code>update_values: *str* | list[*str*]</code> the path ID/s along with the new value/s to be inserted
- <code>comment_start: *str* = ">>"</code> the start of a [custom json comment](#xxx)
- <code>comment_end: *str* = "<<"</code> the end of a [custom json comment](#xxx)
- <code>sep: *tuple[str, str]* = ("->", "::")</code> the separators between the path ID/s and the new value/s

**Returns:** *no return value*
