# `Console`

This class includes methods for logging and other actions within the console.

<br>

### Class Properties

A class property can be accessed with <code>Console.<*property_name*></code>.

-   <code>w: *int*</code> － The current console width in text characters (*if there's no console it returns the default console width* `80`).
-   <code>h: *int*</code> － The current console height in lines (*if there's no console it returns the default console height* `24`).
-   <code>size: *tuple*[*int*, *int*]</code> － A tuple with the console size as <code>(*columns*, *lines*)</code> (*if there's no console it returns the default console size* `(80, 24)`).
-   <code>user: *str*</code> － The name of the current user as a string.
-   <code>is_tty: *bool*</code> － Whether the current output is a terminal/console or not.
-   <code>encoding: *str*</code> － The encoding used by the console (*e.g.* `utf-8`*,* `cp1252`*, …*).
-   <code>supports_color: *bool*</code> － Whether the current console supports ANSI color codes or not.

<br>

### `get_args()`

This method is used to search for the specified args in the command-line arguments and return the results as a special `ParsedArgs` object.<br>
**Params:**
-   <code>arg_parse_configs: *ArgParseConfigs*</code> a dictionary where each key is an alias name for the argument and the key's value is the parsing configuration for that argument
-   <code>flag_value_sep: *str* = "="</code> the character/s used to separate flags from their values

**Returns:** a [`ParsedArgs` object](#parsedargs-object), containing a [`ParsedArgData`](#parsedargdata-object) for each configured argument alias

> [!NOTE]<br>
> Argument values are always returned as lists of strings.<br>
> If you need to convert them to other types (*like `int`, `float`, `bool`, …*), you must do so explicitly.

#### Arg Parse Configs:

The `arg_parse_configs` dictionary can have the following structures for each item:
1.  Simple set of flags (*when no default value is needed*):

```python
"alias_name": {"-f", "--flag"}
```

2.  Dictionary with the`"flags"` set, plus a specified `"default"` value:

```python
"alias_name": {
    "flags": {"-f", "--flag"},
    "default": "some_value",
}
```

3.  Positional value collection using the literals `"before"` or `"after"`:

```python
# COLLECT ALL NON-FLAGGED VALUES THAT APPEAR BEFORE THE FIRST FLAG
"alias_name": "before"
# COLLECT ALL NON-FLAGGED VALUES THAT APPEAR AFTER THE LAST FLAG'S VALUE
"alias_name": "after"
```

*Example:*

If you call the `get_args()` method in your script like this:

```python
parsed_args = Console.get_args({
    "text_before": "before",   # POSITIONAL VALUES BEFORE FIRST FLAG
    "arg1": {"-A", "--arg1"},  # NORMAL FLAGS
    "arg2": {                  # FLAGS WITH SPECIFIED DEFAULT VALUE
        "flags": {"-B", "--arg2"},
        "default": "default value"
    },
    "text_after": "after",     # POSITIONAL VALUES AFTER LAST FLAG'S VALUE
})
```

… and execute the script via the command line like this:

```bash
python script.py "Hello" "World" --arg1=42 "Goodbye"
```

… the `get_args()` method would return a `ParsedArgs` object with the following structure:

```python
ParsedArgs(
    # FOUND 2 VALUES BEFORE THE FIRST FLAG
    text_before = ParsedArgData(exists=True, is_pos=True, values=["Hello", "World"], flag=None),
    # FOUND ONE OF THE SPECIFIED FLAGS WITH A VALUE
    arg1 = ParsedArgData(exists=True, is_pos=False, values=["42"], flag="--arg1"),
    # DIDN'T FIND ANY OF THE SPECIFIED FLAGS, USED THE DEFAULT VALUE
    arg2 = ParsedArgData(exists=False, is_pos=False, values=["default value"], flag=None),
    # FOUND 1 VALUE AFTER THE LAST FLAG'S VALUE
    text_after = ParsedArgData(exists=True, is_pos=True, values=["Goodbye"], flag=None),
)
```

#### `ParsedArgs` Object:

This is the container for parsed command-line arguments, allowing attribute-style access.

**Methods:**
-   `get()` get an arg by its alias or a default value if the alias doesn't exist
-   `dict()` returns all stored args as a dictionary
-   `keys()` returns the aliases of the stored args as `dict_keys([…])`
-   `values()` returns the results of the stored args as `dict_values([…])`
-   `items()` yields tuples of `(alias, ParsedArgData)`
-   `existing()` yields tuples of `(alias, ParsedArgData)` for existing args only
-   `missing()` yields tuples of `(alias, ParsedArgData)` for missing args only

#### `ParsedArgData` Object:

This object represents the result of a parsed command-line argument.

**Properties:**
-   <code>exists: *bool*</code> whether the argument was found in the command-line arguments or not
-   <code>is_pos: *bool*</code> whether the argument is a positional `"before"`/`"after"` argument or not
-   <code>values: *list*[*str*]</code> the list of values associated with the argument
-   <code>flag: *Optional*[*str*]</code> the specific flag that was found (*e.g.* `-v`*,* `-vv`*,* `-vvv`), or `None` for positional args

**Methods:**
-   `get()` shortcut to directly access a value at a specified index and return a default value if the index is out of range
-   `dict()` returns all attributes as a dictionary

<br>

### `pause_exit()`

Will print a prompt and then pause and/or exit the program.<br>
**Params:**
-   <code>prompt: *object* = ""</code> the prompt to print before pausing and/or exiting the program
-   <code>pause: *bool* = True</code> whether to pause the program at the message or not
-   <code>exit: *bool* = False</code> whether to exit the program after the message was printed (*and the program was unpaused if* `pause` *is true*) or not
-   <code>exit_code: *int* = 0</code> the exit code to use if `exit` is true
-   <code>reset_ansi: *bool* = False</code> whether to reset the ANSI formatting after the `prompt` was printed

**Returns:** *no return value*

<br>

### `cls()`

Will clear the console in addition to completely resetting the ANSI formats.<br>
**Params:** *no parameters*<br>
**Returns:** *no return value*

<br>

### `log()`

Will print a nicely formatted log message.<br>
The log message supports special formatting codes. For more detailed information about formatting codes, see the [`format_codes` documentation](https://github.com/xulbux/python-lib-xulbux/wiki/format_codes).<br>
**Params:**
-   <code>title: *Optional*[*str*] = None</code> the title of the log message
-   <code>prompt: *object* = ""</code> the prompt to print before the log message
-   <code>format_linebreaks: *bool* = True</code> whether to format (*indent after*) the line breaks or not
-   <code>start: *str* = ""</code> the string to print before the log message
-   <code>end: *str* = "\n"</code> the string to print after the log message (*default* `\n`)
-   <code>title_bg_color: *Optional*[*str* | *Hexa* | *Rgba*] = None</code> the background color of the title (*console color, RGBA, or HEXA*)
-   <code>default_color: *Optional*[*Hexa* | *Rgba*] = None</code> the default color of the log message
-   <code>tab_size: *int* = 8</code> the number of spaces used for the tab, after the `title` and for formatting line breaks
-   <code>title_px: *int* = 1</code> the number of spaces put on the left and right side of the `title`, inside the title background (*horizontal padding*)
-   <code>title_mx: *int* = 2</code> the number of spaces put on the left and right side of the `title`, outside the title background (*horizontal margin*)

**Returns:** *no return value*

<br>

### `debug()`, `info()`, `done()`, `warn()`, `fail()`, `exit()`

These methods are all presets for the [`Console.log()`](#log) method, with the options to pause at the message and exit the program after the message was printed. That means, they have the same params as the `Console.log()` method, with the two additional ones.<br>
**Additional Params:**
-   <code>active: *bool*</code> whether to print the prompt or not, to easily enable/disable debug logs (*only for the* `debug()` *preset*)
-   <code>pause: *bool*</code> whether to pause the program at the prompt or not (*different default depending on the log preset*)
-   <code>exit: *bool*</code> whether to exit the program after the prompt was printed (*and the program was unpaused if* `pause` *is true*) or not (*different default depending on the log preset*)
-   <code>exit_code: *int*</code> the exit code (`0` *or* `1`) to use if `exit` is true (*different default depending on the log preset*)
-   <code>reset_ansi: *bool*</code> whether to reset the ANSI codes after the prompt was printed (*different default depending on the log preset*)

**Returns:** *no return value*

<br>

### `log_box_filled()`

Will print a box with a colored background, containing a formatted log message.<br>
The `*values` can be formatted with special formatting codes.
For more detailed information about formatting codes, see the [`format_codes` documentation](https://github.com/xulbux/python-lib-xulbux/wiki/format_codes).<br>
**Params:**
-   <code>*values: *object*</code> the box content (*each value is on a new line*)
-   <code>start: *str* = ""</code> the string to print before the log box is printed
-   <code>end: *str* = "\n"</code> the string to print after the log box is printed
-   <code>box_bg_color: *Optional*[*str* | *Rgba* | *Hexa*] = None</code> the background color of the box (*console color, RGBA, or HEXA*)
-   <code>default_color: *Optional*[*Rgba* | *Hexa*] = "#000"</code> the default color of the `*values`
-   <code>w_padding: *int* = 2</code> the horizontal padding (*in chars*) to the box content
-   <code>w_full: *bool* = False</code> whether to make the box be the full console width or not

**Returns:** *no return value*

<br>

### `log_box_bordered()`

Will print a bordered box that can be split with horizontal rules and contains a formatted log message.<br>
The `*values` can be formatted with special formatting codes.
For more detailed information about formatting codes, see the [`format_codes` documentation](https://github.com/xulbux/python-lib-xulbux/wiki/format_codes).<br>
**Params:**
-   <code>*values: *object*</code> the box content (*each value is on a new line*)
-   <code>start: *str* = ""</code> the string to print before
-   <code>end: *str* = "\n"</code> the string to print after
-   <code>border_type: *Literal*["standard", "rounded", "strong", "double"] = "rounded"</code> one of the predefined border character sets
-   <code>border_style: *str* | *Rgba* | *Hexa* = f"dim|{COLOR.GRAY}"</code> the style of the border (*special formatting codes*)
-   <code>default_color: *Optional*[*Rgba* | *Hexa*] = "#000"</code> the default color of the `*values`
-   <code>w_padding: *int* = 2</code> the horizontal padding (*in chars*) to the box content
-   <code>w_full: *bool* = False</code> whether to make the box be the full console width or not
-   <code>indent: *int* = 0</code> the number of spaces to indent the whole box with
-   <code>_border_chars: *Optional*[*tuple*[*str*, ...]] = None</code> define your own border characters set (*overwrites* `border_type`)

**Returns:** *no return value*

#### Horizontal Rules:

If you want to split the box content with horizontal rules, you can do so by putting `{hr}` inside the `*values` at the position where you want the horizontal rule to be.

*Example:*

```python
Console.log_box_bordered(
    "Content",
    "{hr}",
    "More content",
    "Another line",
)
```

… would output:

```console
┌──────────────┐
│ Content      │
├──────────────┤
│ More content │
│ Another line │
└──────────────┘
```

#### Border Types:

The `border_type` can be one of the following predefined border character sets:<br>
(*In an actual console the border-line would be connected with **no gaps** – here it might not be due to rendering limitations.*)
-   `standard` uses the character set `('┌', '─', '┐', '│', '┘', '─', '└', '│', '├', '─', '┤')` which looks like this:

  ```console
  ┌──────────────┐
  │ Content      │
  ├──────────────┤
  │ More content │
  │ Another line │
  └──────────────┘
  ```

-   `rounded` uses the character set `('╭', '─', '╮', '│', '╯', '─', '╰', '│', '├', '─', '┤')` which looks like this:

  ```console
  ╭──────────────╮
  │ Content      │
  ├──────────────┤
  │ More content │
  │ Another line │
  ╰──────────────╯
  ```

-   `strong` uses the character set `('┏', '━', '┓', '┃', '┛', '━', '┗', '┃', '┣', '━', '┫')` which looks like this:

  ```console
  ┏━━━━━━━━━━━━━━┓
  ┃ Content      ┃
  ┣━━━━━━━━━━━━━━┫
  ┃ More content ┃
  ┃ Another line ┃
  ┗━━━━━━━━━━━━━━┛
  ```

-   `double` uses the character set `('╔', '═', '╗', '║', '╝', '═', '╚', '║', '╠', '═', '╣')` which looks like this:

  ```console
  ╔══════════════╗
  ║ Content      ║
  ╠══════════════╣
  ║ More content ║
  ║ Another line ║
  ╚══════════════╝
  ```

#### Border Chars:

You can also define your own border characters set by passing a tuple of 8 strings to the `_border_chars` parameter.
The characters in the tuple correspond to the following border positions:
1.  top-left corner
2.  top border
3.  top-right corner
4.  right border
5.  bottom-right corner
6.  bottom border
7.  bottom-left corner
8.  left border
9.  left horizontal rule connector
10.  horizontal rule
11.  right horizontal rule connector

*Example:*

For an even better visual understanding, this is what gets output with the character set `('A', 'b', 'C', 'd', 'E', 'f', 'G', 'h', 'I', 'j', 'K')`:

```console
AbbbbbbbbbbbbbbC
h Content      d
IjjjjjjjjjjjjjjK
h More content d
h Another line d
GffffffffffffffE
```

<br>

### `confirm()`

This method can be used to ask a yes/no question.<br>
The `prompt` can be formatted with special formatting codes.
For more detailed information about formatting codes, see the [`format_codes` documentation](https://github.com/xulbux/python-lib-xulbux/wiki/format_codes).<br>
**Params:**
-   <code>prompt: *object*</code> the input prompt (*question*)
-   <code>start: *str* = ""</code> the string to print before the question-input
-   <code>end: *str* = ""</code> the string to print after the question-input
-   <code>default_color: *Optional*[*Rgba* | *Hexa*] = None</code> the default color of the question
-   <code>default_is_yes: *bool* = True</code> whether the default answer is yes or no (*if the user continues without entering anything or an unrecognized answer*)

**Returns:**
-   `True` if the user enters `Y` or `yes` and `False` otherwise
-   If the user entered nothing:
    -   `True` if `default_is_yes` is true
    -   `False` if `default_is_yes` is false

<br>

### `multiline_input()`

This method allows for user input including linebreaks.<br>
The `prompt` can be formatted with special formatting codes.
For more detailed information about formatting codes, see the [`format_codes` documentation](https://github.com/xulbux/python-lib-xulbux/wiki/format_codes).<br>
**Params:**
-   <code>prompt: *object*</code> the input prompt
-   <code>start: *str* = ""</code> the string to print before the input
-   <code>end: *str* = "\n"</code> the string to print after the input
-   <code>default_color: *Optional*[*Rgba* | *Hexa*] = None</code> the default color of the input
-   <code>show_keybindings: *bool* = True</code> whether to display the special keybindings before the input or not
-   <code>input_prefix: *str* = " ⮡ "</code> the prefix of the first input line
-   <code>reset_ansi: *bool* = True</code> whether to reset the ANSI codes after the input or not

**Returns:** the user's entry as a string, with linebreaks as `\n`

<br>

### `input()`

This method acts like a standard Python `input()` with the advantage, that you can specify:
-   what text characters the user is allowed to type and
-   the minimum and/or maximum length of the user's input
-   optional mask character (hide user input, e.g. for passwords)
-   reset the ANSI formatting codes after the user continues

The `prompt` can be formatted with special formatting codes.
For more detailed information about formatting codes, see the [`format_codes` documentation](https://github.com/xulbux/python-lib-xulbux/wiki/format_codes).<br>
**Params:**
-   <code>prompt: *object*</code> the input prompt
-   <code>start: *str* = ""</code> the string to print before the input
-   <code>end: *str* = "\n"</code> the string to print after the input
-   <code>default_color: *Optional*[*Rgba* | *Hexa*] = None</code> the default color of the input
-   <code>placeholder: *Optional*[*str*] = None</code> a placeholder text that is shown when the input is empty
-   <code>mask_char: *Optional*[*str*] = None</code> if set, the input will be masked with this character
-   <code>min_len: *Optional*[*int*] = None</code> the minimum length of the input (*required to submit*)
-   <code>max_len: *Optional*[*int*] = None</code> the maximum length of the input (*can't write further if reached*)
-   <code>allowed_chars: *str* = CHARS.ALL</code> a string of characters that are allowed to be inputted (*default allows all characters*)
-   <code>allow_paste: *bool* = True</code> whether to allow pasting text into the input or not
-   <code>validator: *Optional*[*Callable*[[*str*], *Optional*[*str*]]] = None</code> an optional function that takes the current input as a string and returns a string error message if the input is invalid or nothing (`None`) if the input is valid
-   <code>default_val: *Optional*[*T*] = None</code> the default value to return if the input is empty
-   <code>output_type: *type*[*T*] = *str*</code> the type (*class*) to convert the input to before returning it (*will raise an error if conversion fails!*)

**Returns:** the user's entry or the `default_val` converted to the specified `output_type`<br>
**Raises:** `ValueError` `TypeError` if the input couldn't be converted to the specified `output_type`

#### Validator Function:

The validator function is structured the following way:

```python
def my_validator(user_input: str) -> Optional[str]:
    ...
```

*Example:*

An E-Mail input with a simple validator function could therefore look like this:

```python
def email_validator(user_input: str) -> Optional[str]:
    if not re.match(r"[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}", user_input):
        return "Enter a valid E-Mail address (example@domain.com)"

user_input = Console.input(
    prompt="E-Mail: ",
    placeholder="example@domain.com",
    validator=email_validator,
)
```

<br>
<br>

# `ProgressBar`

This class can be used to easily display a nice progress bar in the console.<br>
**Params:**
-   <code>min_width: *int* = 10</code> the minimum width (*greater or equal to* `1`) of the progress bar
-   <code>max_width: *int* = 50</code> the maximum width (*greater or equal to* `min_width`) of the progress bar
-   <code>bar_format: *list*[*str*] | *tuple*[*str*, ...] = …</code> the format strings used to render the progress bar, containing [bar format placeholders](#bar-format-placeholders)
-   <code>limited_bar_format: *list*[*str*] | *tuple*[*str*, ...] = …</code> a simplified format strings used when the console width is too small for the normal `bar_format`
-   <code>sep: *str* = " "</code> the separator string used to join multiple format strings
-   <code>chars: *tuple*[*str*, ...] = …</code> a tuple of characters ordered from full to empty progress (*see [chars](#chars)*)

```python
ProgressBar(
    min_width: int = 10,
    max_width: int = 50,
    bar_format: list[str] | tuple[str, ...] = ["{l}", "|{b}|", "[b]({c})/{t}", "[dim](([i]({p}%)))"],
    limited_bar_format: list[str] | tuple[str, ...] = ["|{b}|"],
    sep: str = " ",
    chars: tuple[str, ...] = ("█", "▉", "▊", "▋", "▌", "▍", "▎", "▏", " ")
)
```

The methods of the `ProgressBar` instance can be used to show, update and hide a progress bar in the console.

There's also an option to use the `ProgressBar` instance as a context manager, which has a few advantages, such as auto hiding the progress bar when exiting the context.

<br>

### `.set_width()`

This method can be used to update the `min_width` and/or the `max_width`.<br>
**Params:**
-   <code>min_width: *Optional*[*int*] = None</code> the new minimum width (*greater or equal to* `1`) of the progress bar (*or* `None` *to not change it*)
-   <code>max_width: *Optional*[*int*] = None</code> the new maximum width (*greater or equal to* `min_width`) of the progress bar (*or* `None` *to not change it*)

**Returns:** *no return value*

<br>

### `.set_bar_format()`

This method can be used to update the `bar_format` and/or the `limited_bar_format`.<br>
The `bar_format` and `limited_bar_format` can additionally be formatted with special formatting codes.
For more detailed information about formatting codes, see the [`format_codes` documentation](https://github.com/xulbux/python-lib-xulbux/wiki/format_codes).<br>
**Params:**
-   <code>bar_format: *Optional*[*list*[*str*] | *tuple*[*str*, ...]] = None</code> the format strings used to render the progress bar, containing [bar format placeholders](#bar-format-placeholders) (*or* `None` *to not change it*)
-   <code>limited_bar_format: *Optional*[*list*[*str*] | *tuple*[*str*, ...]] = None</code> the new format strings of the progress bar, used when the console width is too small for the normal `bar_format` (*or* `None` *to not change it*)
-   <code>sep: *Optional*[*str*] = None</code> the separator string used to join multiple format strings (*or* `None` *to not change it*)

**Returns:** *no return value*

#### Bar Format Placeholders:

The `bar_format` and `limited_bar_format` strings can contain the following placeholders:
-   `{bar}` `{b}` the progress bar itself (*must be present*)
-   `{current}` `{c}` the current progress value (*optional* `:<char>` *format specifier for thousands separator, e.g.* `{c:,}`)
-   `{total}` `{t}` the total progress value (*optional* `:<char>` *format specifier for thousands separator, e.g.* `{t:,}`)
-   `{percent}` `{p}` the current progress in percent (*optional* `:.<num>f` *format specifier to round to specified number of decimal places, e.g.* `{p:.1f}`)
-   `{label}` `{l}` the optional label

<br>

### `.set_chars()`

This method can be used to update the `chars` used to display the progress bar.<br>
**Param:** <code>chars: *tuple*[*str*, ...]</code> a tuple of characters ordered from full to empty progress
**Returns:** *no return value*

#### Chars:

The `chars` tuple must contain at least two characters:
-   the first character represents completely filled sections
-   intermediate characters create smooth transitions
-   the last character represents empty sections

*Example:*

```python
ProgressBar.set_chars(("█", "▓", "▒", "░", " "))
```

<br>

### `show_progress()`

This method can be used to show or update the progress bar.<br>
**Params:**
-   <code>current: *int*</code> the current progress value (*below* `0` *or greater than* `total` *hides the bar*)
-   <code>total: *int*</code> the total progress value (*must be greater than* `0`)
-   <code>label: *Optional*[*str*] = None</code> an optional label which is inserted at the `{label}` or `{l}` placeholder

**Returns:** *no return value*

<br>

### `hide_progress()`

This method can be used to hide the progress bar.<br>
**Params:** *no parameters*<br>
**Returns:** *no return value*

<br>

### `progress_context()`

This method can be used to use the `ProgressBar` instance as a context manager.<br>
**Params:**
-   <code>total: *int*</code> the total progress value (*must be greater than* `0`)
-   <code>label: *Optional*[*str*] = None</code> an optional label which is inserted at the `{label}` or `{l}` placeholder

**Returns:** a context manager which yields a method to update the progress and/or the `label`

#### Usage as Context Manager:

The `ProgressBar` instance can be used as a context manager which yields a method to update the progress and/or the `label`, within the context.<br>
It will also automatically hide the progress bar when exiting the context, even if an error occurs within the context.

*Example:*

```python
with ProgressBar().progress_context(500, "Loading...") as update_progress:
    update_progress(0)  # Show empty bar at start

    for i in range(400):
        # Do some work...
        update_progress(i)  # Update progress

    update_progress(label="Finalizing...")  # Update label

    for i in range(400, 500):
        # Do some work...
        update_progress(i, f"Finalizing ({i})")  # Update both
```

<br>
<br>

# `Throbber`

This class can be used to easily display a nice throbber in the console for indeterminate processes.<br>
**Params:**
-   <code>label: *Optional*[*str*] = None</code> an optional label which is inserted at the `{label}` or `{l}` placeholder
-   <code>throbber_format: *list*[*str*] | *tuple*[*str*, ...] = …</code> the format strings used to render the throbber, containing [throbber format placeholders](#throbber-format-placeholders)
-   <code>sep: *str* = " "</code> the separator string used to join multiple format strings
-   <code>frames: *tuple*[*str*, ...] = …</code> a tuple of strings representing the animation frames
-   <code>interval: *float* = 0.2</code> the time in seconds between each animation frame

```python
Throbber(
    label: Optional[str] = None,
    throbber_format: list[str] | tuple[str, ...] = ["{l}", "[b]({a}) "],
    sep: str = " ",
    frames: tuple[str, ...] = ("·  ", "·· ", "···", " ··", "  ·", "  ·", " ··", "···", "·· ", "·  "),
    interval: float = 0.2
)
```

The methods of the `Throbber` instance can be used to show, update and hide a throbber in the console.

There's also an option to use the `Throbber` instance as a context manager, which has a few advantages, such as auto hiding the throbber when exiting the context.

<br>

### `.set_format()`

This method can be used to update the `throbber_format` and/or the `sep`.<br>
The `throbber_format` can additionally be formatted with special formatting codes.
For more detailed information about formatting codes, see the [`format_codes` documentation](https://github.com/xulbux/python-lib-xulbux/wiki/format_codes).<br>
**Params:**
-   <code>throbber_format: *list*[*str*] | *tuple*[*str*, ...]</code> the format strings used to render the throbber, containing [throbber format placeholders](#throbber-format-placeholders)
-   <code>sep: *Optional*[*str*] = None</code> the separator string used to join multiple format strings

**Returns:** *no return value*

#### Throbber Format Placeholders:

The `throbber_format` strings can contain the following placeholders:
-   `{label}` `{l}` the optional label
-   `{animation}` `{a}` the throbber animation frame (*must be present*)

<br>

### `.set_frames()`

This method can be used to update the `frames` used for the throbber animation.<br>
**Param:** <code>frames: *tuple*[*str*, ...]</code> a tuple of strings representing the animation frames
**Returns:** *no return value*

<br>

### `.set_interval()`

This method can be used to update the `interval` between each animation frame.<br>
**Param:** <code>interval: *int* | *float*</code> the time in seconds between each animation frame
**Returns:** *no return value*

<br>

### `start()`

This method can be used to start the throbber animation and intercept stdout.<br>
**Param:** <code>label: *Optional*[*str*] = None</code> the label to display alongside the throbber
**Returns:** *no return value*

<br>

### `stop()`

This method can be used to stop and hide the throbber and restore normal console output.<br>
**Params:** *no parameters*<br>
**Returns:** *no return value*

<br>

### `update_label()`

This method can be used to update the throbber's label text.<br>
**Param:** <code>label: *Optional*[*str*]</code> the new label text
**Returns:** *no return value*

<br>

### `context()`

This method can be used to use the `Throbber` instance as a context manager.<br>
**Param:** <code>label: *Optional*[*str*] = None</code> the label to display alongside the throbber
**Returns:** a context manager which yields a method to update the label

#### Usage as Context Manager:

The `Throbber` instance can be used as a context manager which yields a method to update the label, within the context.<br>
It will also automatically hide the throbber when exiting the context, even if an error occurs within the context.

*Example:*

```python
with Throbber().context("Starting...") as update_label:
    time.sleep(2)
    update_label("Processing...")
    time.sleep(3)
    update_label("Finishing...")
    time.sleep(2)
```
