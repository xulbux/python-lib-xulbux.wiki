# `Regex`

This class provides methods to dynamically generate complex regex patterns for common use cases.

<br>

### `quotes()`

Generates a regex pattern, that matches pairs of quotes.<br>
**Params:** *no params*<br>
**Returns:** the generated regex pattern (***Attention:** Requires non-standard library* `regex`*, not standard library* `re`*!*)

#### Usage:

The `quotes()` pattern includes two named groups `quote` and `string`, which can be used to extract the type of quote and the content inside the quotes, respectively.

*Example:*

```python
import regex

pattern = Regex.quotes()
text = "Some text with 'single quotes' and \"double quotes\"."
matches = regex.match(pattern, text):
```

For this example you would be able to refer to the matched groups as follows:
-   `matches.group(0)` is `'single quotes'`
-   `matches.group('quote')` is `'`
-   `matches.group('string')` is `single quotes`

<br>

### `brackets()`

Generates a regex pattern, that matches everything inside pairs of brackets, including other nested brackets.<br>
**Params:**
-   <code>bracket1: *str* = "("</code> the opening bracket
-   <code>bracket2: *str* = ")"</code> the closing bracket
-   <code>is_group: *bool* = False</code> whether to make the bracket content a group or not
-   <code>strip_spaces: *bool* = False</code> whether to strip spaces from the bracket content or not
-   <code>ignore_in_strings: *bool* = True</code> whether to ignore the closing bracket if it inside quotes (*strings*) or not

**Returns:** the generated regex pattern (***Attention:** Requires non-standard library* `regex`*, not standard library* `re`*!*)

*Example:*

Matching the default brackets `()`, including the brackets:

```python
pattern = Regex.brackets()
text = "This (is a test) with (nested (brackets))."
matches = regex.findall(pattern, text)
```

Here, `matches` would be:

```python
[
    "(is a test)",
    "(nested (brackets))",
    "(brackets)"
]
```

Matching custom brackets `[]` and treating the content as a group:

```python
pattern = Regex.brackets(bracket1="[", bracket2="]", is_group=True)
text = "List items [item1] and [item2 [nested item]]."
matches = regex.findall(pattern, text)
```

Here, `matches` would be:

```python
[
    "item1",
    "item2 [nested item]",
    "nested item"
]
```

Matching brackets while ignoring closing brackets inside strings:

```python
pattern = Regex.brackets(ignore_in_strings=False)
text = 'func(param = "f(x)")'
matches = regex.findall(pattern, text)
```

Here, `matches` would be:

```python
[
    "(param = \"f(x)\")"
]
```

Matching brackets without stripping spaces of the content:

```python
pattern = Regex.brackets(strip_spaces=False)
text = "Text with ( spaced content ) and (regular content)."
matches = regex.findall(pattern, text)
```

Here, `matches` would be:

```python
[
    "( spaced content )",
    "(regular content)"
]
```

<br>

### `outside_strings()`

Generates a regex pattern that matches the given pattern only when it is not found inside a string (`'…'` *or* `"…"`).<br>
**Param:** <code>pattern: *str* = r".\*"</code> the pattern to match outside strings<br>
**Returns:** the generated regex pattern

#### Usage:

*Example:*

Matching numbers that are not inside strings:

```python
import re

pattern = Regex.outside_strings(r"\d+")
text = 'Number 123 and "string 456" and 789'
matches = re.findall(pattern, text)
```

Here, `matches` would be:

```python
[
    "123",
    "789"
]
```

The number `456` is not matched because it's inside a string.

<br>

### `all_except()`

Generates a regex pattern that matches everything except a specified pattern, unless the pattern is found inside a string (`'…'` *or* `"…"`).<br>
**Params:**
-   <code>disallowed_pattern: *str*</code> the pattern that should not be matched
-   <code>ignore_pattern: *str* = ""</code> a pattern that is always ignored (*useful for exceptions*)
-   <code>is_group: *bool* = False</code> whether to make the matched content a group or not

**Returns:** the generated regex pattern

#### Usage:

*Example:*

Matching everything until the disallowed pattern `>` is hit:

```python
import re

pattern = Regex.all_except(">")
text = "Hello > World"
matches = re.match(pattern, text)
```

Here, `matches` would be:

```python
[
    "Hello "
]
```

Using the `ignore_pattern` parameter to allow a certain pattern, even though it contains the disallowed pattern:

```python
import re

pattern = Regex.all_except(">", "->")
text = "Arrow -> and greater > sign"
match = re.match(pattern, text)
```

Here, the `->` arrow is allowed even though it contains `>`, so `matches` would be:

```python
[
    "Arrow -> and greater "
]
```

<br>

### `func_call()`

Generates a regex pattern that matches function calls and returns two groups: the function name and its arguments.<br>
**Param:** <code>func_name: *Optional*[*str*] = None</code> the specific function name to match (*if* `None`*, matches any function*)<br>
**Returns:** the generated regex pattern (***Attention:** Requires non-standard library* `regex`*, not standard library* `re`*!*)

#### Usage:

The `func_call()` pattern returns two groups:
1.  The function name
2.  The function's arguments (*content inside the parentheses*)

*Example:*

Matching any function call:

```python
import regex

pattern = Regex.func_call()
text = "Call print('hello') and input('prompt')"
matches = regex.findall(pattern, text)
```

Here, `matches` would be:

```python
[
    ("print", "'hello'"),
    ("input", "'prompt'")
]
```

Matching a specific function:

```python
import regex

pattern = Regex.func_call("print")
text = "Call print('hello') and input('prompt') and print('world')"
matches = regex.findall(pattern, text)
```

Here, `matches` would be:

```python
[
    ("print", "'hello'"),
    ("print", "'world'")
]
```

<br>

### `rgba_str()`

Generates a regex pattern that matches RGBA color values inside a string.<br>
**Params:**
-   <code>fix_sep: *str* = ","</code> the separator between color values (*if empty, any non-alphanumeric char can be used*)
-   <code>allow_alpha: *bool* = True</code> whether to allow the alpha (*opacity*) channel or not

**Returns:** the generated regex pattern

#### Usage:

**The RGBA color can be in the formats (*for*** `fix_sep = ','`**):**
-   `rgba(r, g, b)`
-   `rgba(r, g, b, a)` (*if* `allow_alpha=True`)
-   `(r, g, b)`
-   `(r, g, b, a)` (*if* `allow_alpha=True`)
-   `r, g, b`
-   `r, g, b, a` (*if* `allow_alpha=True`)

**Valid ranges:**
-   `r` 0-255 (*int: red*)
-   `g` 0-255 (*int: green*)
-   `b` 0-255 (*int: blue*)
-   `a` 0.0-1.0 (*float: opacity*)

*Example:*

Matching RGBA colors with default separator:

```python
import re

pattern = Regex.rgba_str()
text = "Color rgba(255, 128, 0) and (100, 200, 50, 0.5)"
matches = re.findall(pattern, text)
```

Here, `matches` would be:

```python
[
    ("255", "128", "0", ""),
    ("100", "200", "50", "0.5")
]
```

Matching RGB colors without alpha channel:

```python
import re

pattern = Regex.rgba_str(allow_alpha=False)
text = "Color with rgb(255, 128, 0, 0.5) and without opacity rgb(255, 0, 0)"
matches = re.findall(pattern, text)
```

Here, `matches` would be:

```python
[
    ("255", "128", "0"),
    ("255", "0", "0")
]
```

Using a custom separator:

```python
import re

pattern = Regex.rgba_str(fix_sep="|")
text = "Color 255|128|0"
matches = re.findall(pattern, text)
```

Here, `matches` would be:

```python
[
    ("255", "128", "0", "")
]
```

<br>

### `hsla_str()`

Generates a regex pattern that matches HSLA color values inside a string.<br>
**Params:**
-   <code>fix_sep: *str* = ","</code> the separator between color values (*if empty, any non-alphanumeric char can be used*)
-   <code>allow_alpha: *bool* = True</code> whether to allow the alpha (*opacity*) channel or not

**Returns:** the generated regex pattern

#### Usage:

**The HSLA color can be in the formats (*for*** `fix_sep = ','`**):**
-   `hsla(h, s, l)`
-   `hsla(h, s, l, a)` (*if* `allow_alpha=True`)
-   `(h, s, l)`
-   `(h, s, l, a)` (*if* `allow_alpha=True`)
-   `h, s, l`
-   `h, s, l, a` (*if* `allow_alpha=True`)

**Valid ranges:**
-   `h` 0-360 (*int: hue, optional trailing degree* `°` *sign*)
-   `s` 0-100 (*int: saturation, optional trailing percent* `%` *sign*)
-   `l` 0-100 (*int: lightness, optional trailing percent* `%` *sign*)
-   `a` 0.0-1.0 (*float: opacity*)

*Example:*

Matching HSLA colors with default separator:

```python
import re

pattern = Regex.hsla_str()
text = "Color hsla(240°, 100%, 50%) and (120, 80, 60, 0.8)"
matches = re.findall(pattern, text)
```

Here, `matches` would be:

```python
[
    ("240", "100", "50", ""),
    ("120", "80", "60", "0.8")
]
```

Matching HSL colors without alpha channel:

```python
import re

pattern = Regex.hsla_str(allow_alpha=False)
text = "Color with hsl(240, 100%, 50%, 0.5) and without opacity hsl(360, 100%, 50%)"
matches = re.findall(pattern, text)
```

Here, `matches` would be:

```python
[
    ("240", "100", "50"),
    ("360", "100", "50")
]
```

Using a custom separator:

```python
import re

pattern = Regex.hsla_str(fix_sep=" ")
text = "Color 240 100% 50%"
matches = re.findall(pattern, text)
```

Here, `matches` would be:

```python
[
    ("240", "100", "50", "")
]
```

<br>

### `hexa_str()`

Generates a regex pattern that matches hexadecimal color values inside a string.<br>
**Param:** <code>allow_alpha: *bool* = True</code> whether to allow the alpha (*opacity*) channel or not<br>
**Returns:** the generated regex pattern

#### Usage:

**The HEXA color can be in the formats (*with optional*** `#` **or** `0x` **prefix):**
-   `RGB` (*3-digit short form*)
-   `RGBA` (*4-digit short form, if* `allow_alpha=True`)
-   `RRGGBB` (*6-digit full form*)
-   `RRGGBBAA` (*8-digit full form, if* `allow_alpha=True`)

**Valid ranges:**
-   Every channel from 0-9 and A-F (*case-insensitive*)

*Example:*

Matching HEXA colors with alpha channel:

```python
import re

pattern = Regex.hexa_str()
text = "Colors: #FF0000, 0xABCDEF, F00 and FF000080"
matches = re.findall(pattern, text)
```

Here, `matches` would be:

```python
[
    "FF0000",
    "ABCDEF",
    "F00",
    "FF0000FF"
]
```

Matching HEXA colors without alpha channel:

```python
import re

pattern = Regex.hexa_str(allow_alpha=False)
text = "Without #FF0000 #F00 and with opacity #FF000080 #F008"
matches = re.findall(pattern, text)
```

Here, `matches` would be:

```python
[
    "FF0000",
    "F00",
    "FF0000",
    "F00"
]
```

<br>
<br>

# `LazyRegex`

A class that lazily compiles and caches regex patterns on first access.<br>
**Param:** <code>\*\*patterns: *str*</code> keyword arguments where the key is the name of the pattern and the value is the regex pattern string to compile

```python
LazyRegex(
    **patterns: str
)
```

This class allows you to define regex patterns as strings, but they are only compiled into regex objects when they are first accessed.

This can improve startup time if you have many complex regex patterns but only use a few of them.<br>
This also improves performance by avoiding recompilation of the same pattern multiple times, if the pattern is used frequently.

Additionally, the patterns are always compiled using the `regex` library, as it supports more advanced features than the standard library `re`.

#### Usage:

Flags can be included in the pattern strings using the standard regex syntax:
-   `(?i)` for case-insensitive matching
-   `(?m)` for multi-line matching
-   `(?im)` for both case-insensitive and multi-line matching
-   etc.

The defined patterns can be accessed as attributes of the `LazyRegex` instance.

*Example:*

```python
PATTERNS = LazyRegex(
    email=r"(?i)[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}",
    phone=r"\+?\d{1,3}[-.\s]?\(?\d{1,4}\)?[-.\s]?\d{1,4}[-.\s]?\d{1,9}"
)

# ACCESSING 'email' COMPILES AND CACHES IT FOR FUTURE USE
match = PATTERNS.email.match("test@example.com")

# ACCESSING 'phone' COMPILES AND CACHES IT FOR FUTURE USE
match = PATTERNS.phone.match("+1-555-0199")
```
