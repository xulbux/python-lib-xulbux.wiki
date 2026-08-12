# `Data`

This class includes methods to work with nested data structures (*dictionaries and lists*).

<br>

### `serialize_bytes()`

This method will convert a `bytearray()` or `bytes()` object to a JSON-compatible format (*dictionary*) with explicit keys.<br>
**Param:** <code>data: *bytes* | *bytearray*</code> the data to serialize<br>
**Returns:** the serialized data as a dictionary:<br>

```python
# bytes("Hello world!", "utf-8")
{"bytes": "Hello world!", "encoding": "utf-8"}

# bytearray("Bye world!", "utf-8")
{"bytearray": "Bye world!", "encoding": "utf-8"}
```

<br>

### `deserialize_bytes()`

This method will convert a JSON-compatible format (*dictionary*) with explicit keys back to a `bytearray()` or `bytes()` object.<br>
**Param:** <code>obj: *dict*[*str*, *str*]</code> the data to deserialize<br>
**Returns:** the deserialized data<br>
**Raises:** `ValueError` if the data couldn't be deserialized

<br>

### `chars_count()`

This method will return the sum of the amount of all the characters (*including the keys if it's a dictionary*) in data.<br>
**Param:** <code>data: *DataObj*</code> the data to count the characters in<br>
**Returns:** the sum of the amount of all the characters

<br>

### `strip()`

This method will remove all leading and trailing whitespaces from data items.<br>
**Param:** <code>data: *DataObj*</code> the data to strip<br>
**Returns:** the stripped data

<br>

### `remove_empty_items()`

This method will remove empty items from data.<br>
**Params:**
-   <code>data: *DataObj*</code> the data to remove empty items from
-   <code>spaces_are_empty: *bool* = False</code> whether to count items with only spaces as empty

**Returns:** the data with the empty items removed

<br>

### `remove_duplicates()`

This method will remove duplicate items from data.<br>
**Param:** <code>data: *DataObj*</code> the data to remove duplicates from<br>
**Returns:** the data with the duplicates removed

<br>

### `remove_comments()`

This method will remove custom defined comments from the data's keys, items and values.<br>
**Params:**
-   <code>data: *DataObj*</code> the data to remove comments from
-   <code>comment_start: *str* = ">>"</code> the string that marks the start of a comment
-   <code>comment_end: *str* = "<<"</code> the string that marks the end of a comment
-   <code>comment_sep: *str* = ""</code> a string with which a comment will be replaced, if it is in the middle of a string

**Returns:** the data with the comments removed

#### Data Comments:

Comments can be placed in the values, but also keys of the data. With comments, you can leave a quick note, but you can also easily comment big parts of the data:

```python
data = {
    "key1": [
        ">> COMMENT IN THE BEGINNING OF THE STRING <<  value1",
        "value2  >> COMMENT IN THE END OF THE STRING",
        "val>> COMMENT IN THE MIDDLE OF THE STRING <<ue3",
        ">> FULL VALUE IS A COMMENT  value4"
    ],
    ">> FULL KEY + ALL ITS VALUES ARE A COMMENT  key2": [
        "value",
        "value",
        "value"
    ],
    "key3": ">> ALL THE KEYS VALUES ARE COMMENTS  value"
}

processed_data = Data.remove_comments(
    data,
    comment_start=">>",
    comment_end="<<",
    comment_sep="__"
)
```

For this example, `processed_data` would be:

```python
{
    "key1": [
        "value1",
        "value2",
        "val__ue3"
    ],
    "key3": None
}
```

*This is because:*<br>
For `key1`, all the comments will just be removed, except at `value3` and `value4`:<br>
 `value3` The comment is removed, and the parts left and right are joined through `comment_sep`.<br>
 `value4` The whole value is removed, since the whole value was a comment.<br>
For `key2`, the key, including its whole values will be removed.<br>
For `key3`, since all its values are just comments, the key will still exist, but with a value of `None`.

<br>

### `is_equal()`

This method will check if two data structures are equal (*comments not ignored*).<br>
**Params:**
-   <code>data1: *DataObj*</code> the first data structure to compare
-   <code>data2: *DataObj*</code> the second data structure to compare
-   <code>ignore_paths: *str* | *list*[*str*] = ""</code> parts of the structure to ignore while comparing (*see* [`Data.get_path_id()`](#value-paths))
-   <code>path_sep: *str* = "->"</code> the separator to separate the parts of the path (*see* [`Data.get_path_id()`](#path-separator))
-   <code>comment_start: *str* = ">>"</code> the string that marks the start of a comment (*see* [`Data.remove_comments()`](#data-comments))
-   <code>comment_end: *str* = "<<"</code> the string that marks the end of a comment (*see* [`Data.remove_comments()`](#data-comments))

**Returns:** `True` if the data structures are equal, `False` otherwise

<br>

### `get_path_id()`

This method generates a unique ID based on the path to a specific value within a nested data structure.<br>
**Params:**
-   <code>data: *DataObj*</code> the data structure to get the path ID from
-   <code>value_paths: *str* | *list*[*str*]</code> the path/s to the value/s to be updated
-   <code>path_sep: *str* = "->"</code> the separator to separate the parts of the path
-   <code>comment_start: *str* = ">>"</code> the string that marks the start of a comment (*see* [`Data.remove_comments()`](#data-comments))
-   <code>comment_end: *str* = "<<"</code> the string that marks the end of a comment (*see* [`Data.remove_comments()`](#data-comments))
-   <code>ignore_not_found: *bool* = False</code> if `True`, will not raise an exception if a path from `value_paths` is not found and instead return `None`

**Returns:** the generated path ID/s

#### Value Paths:

To more easily explain `value_paths`, we'll take this data structure for an example:

```python
{
    "healthy": {
        "fruit": ["apples", "bananas", "oranges"],
        "vegetables": ["carrots", "broccoli", "celery"]
    }
}
```

… if we would want to target the list item `"apples"`, our value-path would be `healthy->fruit->apples`. This is because the item `"apples"` is under the key `"fruit"` with the parent dictionary `"healthy"`.<br>
If we don't know that the list item is `"apples"` we can also use the list index of that item, so `healthy->fruit->0`, since the index of `"apples"` in the list under `healthy->fruit` is `0`.

#### Path Separator:

The `path_sep` parameter is the separator between the keys/indexes in the value-path. In the [example above](#value-paths), `->` is used as the separator (*which is also the default separator*).

<br>

### `get_value_by_path_id()`

This method tries to retrieve a value, using the provided path ID (*generated with* [`Data.get_path_id()`](#data-getpathid)), within a nested data structure.<br>
**Params:**
-   <code>data: *DataObj*</code> the data structure to get the value from
-   <code>path_id: *str*</code> the path ID to get the value from
-   <code>get_key: *bool* = False</code> whether to return the value's key instead of the value itself

**Returns:** the value (*or key*) from the path ID location, as long as the structure of `data` hasn't changed since creating the path ID to that value.

<br>

### `set_value_by_path_id()`

This method updates a value (*or a list of values*), using the provided path ID (*generated with* [`Data.get_path_id()`](#data-getpathid)), within a nested data structure.<br>
**Params:**
-   <code>data: *DataObj*</code> the data structure to update values in
-   <code>update_values: *dict*[*str*, *Any*]</code> the path ID/s along with the new value/s to be inserted

**Returns:** the updated data structure

#### Update Values:

The `update_values` parameter is a dictionary with the path IDs as keys and the new value/s to be inserted at the location specified by that ID:

```python
{
    "1>012": "new value 1",  # REPLACE OLD VALUE WITH A NEW STRING VALUE
    "1>203": [123, "abc"],   # REPLACE OLD VALUE WITH A LIST
    ...
}
```

<br>

### `render()`

This method converts a nested data structure into a nicely formatted string.<br>
**Params:**
-   <code>data: *DataObj*</code> the data structure to convert
-   <code>indent: *int* = 4</code> the number of spaces used to indent the data structure
-   <code>compactness: *int* = 1</code> the level of compactness of the data structure
-   <code>max_width: *int* = 127</code> the maximum amount of characters a line in the formatted data structure can have
-   <code>sep: *str* = ", "</code> the separator to use inside the formatted data structure
-   <code>as_json: *bool* = False</code> whether to format the data structure in JSON format
-   <code>syntax_highlighting: *dict*[*str*, *str*] | *bool* = False</code> a dictionary defining the [syntax highlighting styles](#syntax-highlighting) or `True` to apply default syntax highlighting styles or `False`/`None` to disable syntax highlighting

**Returns:** the formatted data structure as a string

#### Compactness:

The `compactness` parameter can be set to three different levels:
-   `0` expands everything possible
-   `1` only expands if there are other data structures inside the current item/value or if a line's characters amount is more than `max_width`
-   `2` keeps everything collapsed (*everything on one line*)

<br>

### `print()`

This method prints a nested data structure in a nicely formatted way, including optional syntax highlighting.<br>
**Params:**
-   <code>data: *DataObj*</code> the data structure to print
-   <code>indent: *int* = 4</code> the number of spaces used to indent the data structure
-   <code>compactness: *int* = 1</code> the [level of compactness](#compactness) of the data structure
-   <code>max_width: *int* = 127</code> the maximum amount of characters a line in the formatted data structure can have
-   <code>sep: *str* = ", "</code> the separator to use inside the formatted data structure
-   <code>end: *str* = "\n"</code> the string to use at the end of the formatted data structure
-   <code>as_json: *bool* = False</code> whether to print the data structure in JSON format
-   <code>syntax_highlighting: *dict*[*str*, *str*] | *bool* = {}</code> a dictionary defining the syntax highlighting styles (*see below*) or `False`/`None` to disable syntax highlighting

**Returns:** *no return value*

#### Syntax Highlighting:

The `syntax_highlighting` dictionary has 5 keys for each part of the data.<br>
The key's values are the formatting codes (*see the [`format_codes` documentation](https://github.com/xulbux/python-lib-xulbux/wiki/format_codes)*) to apply to this data part.<br>

The 5 keys are:
-   `str` the color of strings in the data structure (*default is* `"br:blue"`)
-   `number` the color of numbers in the data structure (*default is* `"br:magenta"`)
-   `literal` the color of literals in the data structure (*default is* `"magenta"`)
-   `type` the color of displayed types (*e.g.* `bytes`) in the data structure (*default is* `"i|green"`)
-   `punctuation` the color of punctuation in the data structure (*default is* `"br:black"`)

The keys put in the dictionary from the `syntax_highlighting` parameter will overwrite the default styles.

*Example:*

To only change the color of strings from the default `"br:blue"` to for example `u|#0F0` (*underlined & green*), we just add that one dictionary key with the style we want to the param `syntax_highlighting`:<br>

```python
Data.print(
    data,
    syntax_highlighting={
        "str": "u|#0F0"
    },
)
```

The syntax highlighting can be completely disabled by setting the `syntax_highlighting` parameter to `False`.
