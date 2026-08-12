# `Json`

This class provides methods to read, create and update JSON files,
with support for comments inside the JSON data.

<br>

### `read()`

This method will replace all special space characters with normal spaces.<br>
**Params:**
-   <code>json_file: *str*</code> the path to the json file
-   <code>comment_start: *str* = ">>"</code> the start of a [custom json comment](https://github.com/xulbux/python-lib-xulbux/wiki/data#data-comments)
-   <code>comment_end: *str* = "<<"</code> the end of a [custom json comment](https://github.com/xulbux/python-lib-xulbux/wiki/data#data-comments)
-   <code>return_original: *bool* = False</code> whether to also return the original data, including comments

**Returns:** the JSON data as a dictionary or a tuple with `(processed_data, original_data)`

<br>

### `create()`

This method will create a nicely formatted JSON file from a dictionary.<br>
**Params:**
-   <code>json_file: *str*</code> the file name or path, with or without file extension
-   <code>data: *dict*</code> the data to be written to the file
-   <code>indent: *int* = 2</code> the amount of spaces to use for indentation
-   <code>compactness: *int* = 1</code> how compact the data should be formatted (*see* [`Data.render()`](https://github.com/xulbux/python-lib-xulbux/wiki/data#compactness))
-   <code>force: *bool* = False</code> whether to overwrite the file if it already exists

**Returns:** the absolute path of the created file as `pathlib.Path`

<br>

### `update()`

Update single/multiple values inside JSON files, without needing to know the rest of the data.<br>
**Params:**
-   <code>json_file: *str*</code> the path to the json file
-   <code>update_values: *dict*[*str*, *Any*]</code> the value-path/s along with the new value/s to be inserted
-   <code>comment_start: *str* = ">>"</code> the start of a [custom json comment](https://github.com/xulbux/python-lib-xulbux/wiki/data#data-comments)
-   <code>comment_end: *str* = "<<"</code> the end of a [custom json comment](https://github.com/xulbux/python-lib-xulbux/wiki/data#data-comments)
-   <code>path_sep: *str* = "->"</code> the separator of the value-path parts (*see* [`Data.get_path_id()`](https://github.com/xulbux/python-lib-xulbux/wiki/data#path-separator))

**Returns:** *no return value*

#### Update Values:

The `update_values` parameter is a dictionary, where the keys are the paths to the data to update, and the values are the new values to set.

*Example:*

For this JSON data:

```json
{
  "healthy": {
    "fruit": ["apples", "bananas", "oranges"],
    "vegetables": ["carrots", "broccoli", "celery"]
  }
}
```

… the `update_values` dictionary could look like this:

```python
{
    # CHANGE VALUE "apples" TO "strawberries"
    "healthy->fruit->0": "strawberries",
    # CHANGE VALUE UNDER KEY "vegetables" TO [1, 2, 3]
    "healthy->vegetables": [1, 2, 3]
}
```

In this example, if you want to change the value of `"apples"`, you can use `healthy->fruit->apples` as the value-path.<br>
If you don't know that the first list item is `"apples"`, you can use the items list index inside the value-path, so `healthy->fruit->0`.<br>
⇾ **If the given value-path doesn't exist, it will be created.**
