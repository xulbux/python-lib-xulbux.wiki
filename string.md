# `String`

This class provides various utility methods for string manipulation and conversion.

<br>

### `to_type()`

This method will try to convert a string to a fitting Python type or structure (*a string* `"{'key': ['val1', 'val2']}"` *becomes a dictionary* `{"key": ["val1", "val2"]}`).<br>
**Param:** <code>string: *str*</code> the string to be converted to its type<br>
**Returns:** the string as a type

<br>

### `normalize_spaces()`

This method will replace all special space characters with normal spaces.<br>
**Params:**
- <code>string: *str*</code> the string to normalize
- <code>tab_spaces: *int* = 4</code> the amount of spaces to replace tab characters with (*default* `4`)

**Returns:** the string with all spaces normalized

<br>

### `escape()`

This method will escape all of Python's special characters (*e.g.* `\n`*,* `\t`*, …*) and quotes inside a string.<br>
**Params:**
- <code>string: *str*</code> the string to escape
- <code>str_quotes: *str* = '"'</code> the quotes, the string will later be inside of

**Returns:** The string with special characters and quotes escaped

#### String Quotes Escaping:

If the string is later placed in double-quotes like `"some string"` then `str_quotes` should be `"`.<br>
The same thing goes for a string like `'another string'`, in which case `str_quotes` should be `'`.

The quotes will be escaped the following way:
1. If `str_quotes` is `"` and the given string is `some "string" inside a string`, the quotes will be escaped, so the output is `some \"string\" inside a string`.
2. If `str_quotes` is `'`, though, and the given string is `some "string" inside a string`, the quotes will not be escaped because their not the same type of quotes.

<br>

### `is_empty()`

This method will simply check if the input is considered an empty string.<br>
**Params:**
- <code>string: *Optional*[*str*]</code> the string to check (*or* `None`*, which is considered empty*)
- <code>spaces_are_empty: *bool* = False</code> if true, strings consisting only of spaces are also considered empty

**Returns:** `True` if the string is empty, `False` otherwise

<br>

### `single_char_repeats()`

This method checks if the given string consists of only the same character and if yes, returns the number of times that character is present.<br>
**Params:**
- <code>string: *str*</code> the string to check
- <code>char: *str*</code> the character to check for

**Returns:**<br>
if the string consists of only the same `char`, it returns the number of times the character is present<br>
if the string doesn't consist of only the same character, it returns `False`

<br>

### `decompose()`

This method will decompose a cased string into its individual parts.<br>
**Params:**
- <code>case_string: *str*</code> the string to decompose
- <code>seps: *str* = "-_"</code> the characters that separate the parts
- <code>lower_all: *bool* = True</code> whether to lowercase all the parts

**Returns:** a list with the decomposed string parts

<br>

### `to_camel_case()`

This method will convert a string of any type of casing to UpperCamelCase or lowerCamelCase.<br>
**Params:**
- <code>string: *str*</code> the string to convert
- <code>upper: *bool* = True</code> whether to convert to UpperCamelCase

**Returns:** the string with the new casing

<br>

### `to_delimited_case()`

This method will convert a string of any type of casing to a delimited string.<br>
**Params:**
- <code>string: *str*</code> the string to convert
- <code>delimiter: *str* = "_"</code> the delimiter to use
- <code>screaming: *bool* = False</code> whether to use screaming case (*all parts in uppercase*)

**Returns:** the string with the new delimited casing

<br>

### `get_lines()`

This method will split the given string by newlines and optionally remove empty lines.<br>
**Params:**
- <code>string: *str*</code> the string to split
- <code>remove_empty_lines: *bool* = False</code> whether to remove empty lines

**Returns:** a list with the split lines

<br>

### `remove_consecutive_empty_lines()`

This method will remove consecutive empty lines from the given string, up to `max_consecutive` empty lines.<br>
**Params:**
- <code>string: *str*</code> the string to remove consecutive empty lines from
- <code>max_consecutive: *int* = 0</code> the maximum amount of consecutive empty lines to keep

**Returns:** the string with consecutive empty lines removed

<br>

### `split_count()`

This method will split the given string every `count` characters.<br>
**Params:**
- <code>string: *str*</code> the string to split
- <code>count: *int*</code> the number of characters by which the string is split

**Returns:** a list with the split string parts
