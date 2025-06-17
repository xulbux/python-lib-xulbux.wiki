# `Regex`
This class includes methods that dynamically generate templates for long, complex regex patterns.

<br>

### `quotes()`

Generates a regex pattern, that matches pairs of quotes.<br>
**Params:** *no params*<br>
**Returns:** the generated regex pattern (***Attention:** Requires non-standard library `regex`, not standard library `re`!*)

##### Usage:

The `quotes()` pattern includes two named groups `quote` and `string`, which can be used to extract the type of quote and the content inside the quotes, respectively.

*Example:*

```python
import regex

pattern = Regex.quotes()
text = "Some text with 'single quotes' and \"double quotes\"."
match = regex.match(pattern, text):
```
For this example you would be able to refer to the matched groups as follows:
- `match.group(0)` is `'single quotes'`
- `match.group('quote')` is `'`
- `match.group('string')` is `single quotes`

<br>

### `brackets()`

Generates a regex pattern, that matches everything inside pairs of brackets, including other nested brackets.<br>
**Params:**
- <code>bracket1: *str* = "("</code> the opening bracket
- <code>bracket2: *str* = ")"</code> the closing bracket
- <code>is_group: *bool* = False</code> whether to make the bracket content a group or not
- <code>strip_spaces: *bool* = True</code> whether to strip spaces from the content of the brackets or not
- <code>ignore_in_strings: *bool* = True</code> whether to ignore the closing bracket if it inside quotes (*strings*) or not

**Returns:** the generated regex pattern (***Attention:** Requires non-standard library `regex`, not standard library `re`!*)

*Example:*

Matching the default brackets `()`, including the brackets:
```python
pattern = Regex.brackets()
text = "This (is a test) with (nested (brackets))."
match = regex.findall(pattern, text)
```
Here, `match` would be a list:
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
match = regex.findall(pattern, text)
```
Here, `match` would be a list:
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
match = regex.findall(pattern, text)
```
Here, `match` would be a list:
```python
[
    "(param = \"f(x)\")"
]
```

Matching brackets without stripping spaces of the content:
```python
pattern = Regex.brackets(strip_spaces=False)
text = "Text with ( spaced content ) and (regular content)."
match = regex.findall(pattern, text)
```
Here, `match` would be a list:
```python
[
    "( spaced content )",
    "(regular content)"
]
```

<br>

### `outside_strings()`

... WIP ...
