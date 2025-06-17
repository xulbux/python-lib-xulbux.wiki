# `Console`
This class includes methods for logging and other actions within the console.

<br>

### Class Properties

A class property can be accessed with <code>Console.<*property name*></code>.

`w` the current console width in text characters (*if there's no console it returns the default console width* `80`)<br>
`h` the current console height in lines (*if there's no console it returns the default console height* `24`)<br>
`wh` a tuple with the console size as <code>(*columns*, *lines*)</code> (*if there's no console it returns the default console size* `(80, 24)`)<br>
`usr` the current username

<br>

### `get_args()`

This method is used to get the command arguments, for if the current file is run via the console as a command.<br>
**Params:**
- <code>find_args: *dict*</code> a dictionary that specifies, which arguments you are looking for and under which alias they should be returned
- <code>allow_spaces: *bool* = False</code> whether to take spaces as separator of arg values or as part of an arg value

**Returns:** an `Args` object, with the specified aliases and two values per alias:
1. `exists` is `True` if one of the listed arguments is found and `False` otherwise
2. `value` is the value of the argument (`None` *if the argument has no value*)

#### Find arguments:

The `find_args` parameter is a dictionary, where the keys specify under which alias the argument will be returned.
The value of a key is one of the following two options:
- a list of strings, which are the arg flags to look for (*e.g.* `["-f", "--file"]`)
- a dictionary with the following keys:
  - `flags` (<code>list[*str*]</code>) the arg flags to look for (*e.g.* `["-f", "--file"]`)
  - `default` (`Any`) the default value of the argument if it is not found

*Example:*

If we want to be able to pass a filepath, a list of numbers, activate debugging mode and get help, the `find_args` could look like this:
```python
ARGS = Console.get_args({
    "filepath": ["-f", "--file", "-p", "--path"],
    "numbers": {
        "flags": ["-n", "--numbers"],
        "default": 0,
    },
    "debug": ["-d", "--debug"],
    "help": ["-h", "--help"],
})
```

The script containing this function could then be executed via the command line like this:
```console
python script.py -f /path/to/file --debug
```
And therefore the method would return:
```python
Args(
    # FOUND ONE OF THE SPECIFIED FLAGS WITH A FOLLOWING VALUE
    filepath=ArgResult(exists=True, value="/path/to/file"),
    # DIDN'T FIND ANY OF THE SPECIFIED FLAGS AND USES DEFAULT VALUE
    numbers=ArgResult(exists=False, value=0),
    # FOUND ONE OF THE SPECIFIED FLAGS BUT NO FOLLOWING VALUE
    debug=ArgResult(exists=True, value=None),
    # DIDN'T FIND ANY OF THE SPECIFIED FLAGS AND HAS NO DEFAULT VALUE
    help=ArgResult(exists=False, value=None),
)
```
So if we here would want to check the `filepath` args value, we can access it like this:
```python
ARGS.filepath.value
```

#### Returned `Args` object:

This is the object that stores found command arguments under their aliases with their results.
The `Args` object also has some helpful methods:
- `len(ARGS)` returns the number of args stored in the object
- `ARGS.dict()` returns the stored args as a dictionary
- `ARGS.keys()` returns the aliases of the stored args as `dict_keys([...])`
- `ARGS.values()` returns the results of the stored args as `dict_values([...])`
- `ARGS.items()` returns the aliases and results of the stored args as `dict_items([...])`

<br>

### `pause_exit()`

Will print a prompt and then pause and/or exit the program.<br>
**Params:**
- <code>pause: *bool* = False</code> whether to pause the program at the message or not
- <code>exit: *bool* = False</code> whether to exit the program after the message was printed (*and the program was unpaused if* `pause` *is true*) or not
- <code>prompt: *str* = ""</code> the prompt to print before pausing and/or exiting the program
- <code>exit_code: *int* = 0</code> the exit code to use if `exit` is true
- <code>reset_ansi: *bool* = False</code> whether to reset the ANSI codes after the message was printed

**Returns:** *no return value*

<br>

### `cls()`

Will clear the console in addition to completely resetting the ANSI formats.<br>
**Params:** *no parameters*<br>
**Returns:** *no return value*

<br>

### `log()`

Will print a nicely formatted log message.<br>
The log message supports special formatting codes. For more detailed information about formatting codes, see the [`xx_format_codes` documentation](https://github.com/XulbuX/PythonLibraryXulbuX/wiki/xx_format_codes).<br>
**Params:**
- <code>title: *str*</code> the title of the log message
- <code>prompt: *object* = ""</code> the prompt to print before the log message
- <code>format_linebreaks: *bool* = True</code> whether to format (*indent after*) the line breaks or not
- <code>start: *str* = ""</code> the string to print before the log message
- <code>end: *str* = "\n"</code> the string to print after the log message (*default* `\n`)
- <code>title_bg_color: Optional[Hexa | Rgba] = None</code> the background color of the title
- <code>default_color: Optional[Hexa | Rgba] = None</code> the default color of the log message
- <code>_console_tabsize: *int* = 8</code> the tab size of the console (*should not have to be changed, since per default the console uses 8 spaces for tabs*)

**Returns:** *no return value*

<br>

### `debug()`, `info()`, `done()`, `warn()`, `fail()`, `exit()`

These methods are all presets for the [`Console.log()`](#log) method, with the options to pause at the message and exit the program after the message was printed. That means, they have the same params as the `Console.log()` method, with the two additional ones.<br>
**Additional Params:**
- <code>active: *bool*</code> whether to print the message or not, to easily enable/disable debug logs (*not all presets have this parameter*)
- <code>pause: *bool*</code> whether to pause the program at the message or not (*different default depending on the log preset*)
- <code>exit: *bool*</code> whether to exit the program after the message was printed (*and the program was unpaused if* `pause` *is true*) or not (*different default depending on the log preset*)
- <code>reset_ansi: *bool*</code> whether to reset the ANSI codes after the message was printed (*not all presets have this parameter* | *different default depending on the log preset*)

**Returns:** *no return value*

<br>

### `log_box_filled()`

Will print a box with a colored background, containing a formatted log message.<br>
The `*values` can be formatted with special formatting codes.
For more detailed information about formatting codes, see the [`xx_format_codes` documentation](https://github.com/XulbuX/PythonLibraryXulbuX/wiki/xx_format_codes).<br>
**Params:**
- <code>*values: *object*</code> the box content (*each value is on a new line*)
- <code>start: *str* = ""</code> the string to print before the log box is printed
- <code>end: *str* = "\n"</code> the string to print after the log box is printed
- <code>box_bg_color: *str* | Rgba | Hexa = "green"</code> the background color of the box
- <code>default_color: Optional[Rgba | Hexa] = "#000"</code> the default color of the `*values`
- <code>w_padding: *int* = 2</code> the horizontal padding (*in chars*) to the box content
- <code>w_full: *bool* = False</code> whether to make the box be the full console width or not

**Returns:** *no return value*

<br>

### `log_box_bordered()`

Will print a bordered box, containing a formatted log message.<br>
The `*values` can be formatted with special formatting codes.
For more detailed information about formatting codes, see the [`xx_format_codes` documentation](https://github.com/XulbuX/PythonLibraryXulbuX/wiki/xx_format_codes).<br>
**Params:**
- <code>*values: *object*</code> the box content (*each value is on a new line*)
- <code>start: *str* = ""</code> the string to print before
- <code>end: *str* = "\n"</code> the string to print after
- <code>border_type: Literal["standard", "rounded", "strong", "double"] = "rounded"</code> one of the predefined border character sets
- <code>border_style: *str* | Rgba | Hexa = f"dim|{COLOR.gray}"</code> the style of the border (*special formatting codes*)
- <code>default_color: Optional[Rgba | Hexa] = "#000"</code> the default color of the `*values`
- <code>w_padding: *int* = 2</code> the horizontal padding (*in chars*) to the box content
- <code>w_full: *bool* = False</code> whether to make the box be the full console width or not
- <code>_border_chars: Optional[tuple[*str*,*str*,*str*,*str*,*str*,*str*,*str*,*str*]] = None</code> define your own border characters set (*overwrites* `border_type`)

**Returns:** *no return value*

#### Border types:
The `border_type` can be one of the following predefined border character sets:<br>
(*In an actual console the horizontal **and** vertical lines should be connected.*)
- `standard` uses the character set `('┌', '─', '┐', '│', '┘', '─', '└', '│')` which looks like this:
  ```console
  ┌──────────────┐
  │ Content      │
  │ More content │
  └──────────────┘
  ```
- `rounded` uses the character set `('╭', '─', '╮', '│', '╯', '─', '╰', '│')` which looks like this:
  ```console
  ╭──────────────╮
  │ Content      │
  │ More content │
  ╰──────────────╯
  ```
- `strong` uses the character set `('┏', '━', '┓', '┃', '┛', '━', '┗', '┃')` which looks like this:
  ```console
  ┏━━━━━━━━━━━━━━┓
  ┃ Content      ┃
  ┃ More content ┃
  ┗━━━━━━━━━━━━━━┛
  ```
- `double` uses the character set `('╔', '═', '╗', '║', '╝', '═', '╚', '║')` which looks like this:
  ```console
  ╔══════════════╗
  ║ Content      ║
  ║ More content ║
  ╚══════════════╝
  ```

#### Border chars:
You can also define your own border characters set by passing a tuple of 8 strings to the `_border_chars` parameter.
The characters in the tuple correspond to the following border positions:
1. top-left corner
2. top border
3. top-right corner
4. right border
5. bottom-right corner
6. bottom border
7. bottom-left corner
8. left border

*Example:*

For an even better visual understanding, this is what gets output with the character set `('A', 'b', 'C', 'd', 'E', 'f', 'G', 'h')`:
```console
AbbbbbbbbbbbbbbC
h Content      d
h More content d
GffffffffffffffE
```

<br>

### `confirm()`

This method can be used to ask a yes/no question.<br>
The `prompt` can be formatted with special formatting codes.
For more detailed information about formatting codes, see the [`xx_format_codes` documentation](https://github.com/XulbuX/PythonLibraryXulbuX/wiki/xx_format_codes).<br>
**Params:**
- <code>prompt: *object*</code> the prompt to print before the question
- <code>start: *str* = ""</code> the string to print before the question
- <code>end: *str* = "\n"</code> the string to print after the question
- <code>default_color: Optional[Rgba | Hexa] = COLOR.cyan</code> the default color of the question
- <code>default_is_yes: *bool* = True</code> whether the default answer is yes or no (*if the user continues without entering anything or an unrecognized answer*)

**Returns:**
- `True` if the user enters `Y` or `yes` and `False` otherwise
- If the user entered nothing:
  - `True` if `default_is_yes` is true
  - `False` if `default_is_yes` is false

<br>

### `multiline_input()`

This method allows for user input including linebreaks.<br>
The `prompt` can be formatted with special formatting codes.
For more detailed information about formatting codes, see the [`xx_format_codes` documentation](https://github.com/XulbuX/PythonLibraryXulbuX/wiki/xx_format_codes).<br>
**Params:**
- <code>prompt: *object*</code> the prompt to print before the input
- <code>start: *str* = ""</code> the string to print before the input
- <code>end: *str* = "\n"</code> the string to print after the input
- <code>default_color: Optional[Rgba | Hexa] = COLOR.cyan</code> the default color of the input
- <code>show_keybindings: *bool* = True</code> whether to display the special keybindings before the input or not
- <code>input_prefix: *str* = " ⮡ "</code> the prefix of the first input line
- <code>reset_ansi: *bool* = True</code> whether to reset the ANSI codes after the input or not

**Returns:** the user's entry as a string, with linebreaks as `\n`

<br>

### `restricted_input()`

This method acts like a standard Python `input()` with the advantage, that you can specify:
- what text characters the user is allowed to type and
- the minimum and/or maximum length of the user's input
- optional mask character (hide user input, e.g. for passwords)
- reset the ANSI formatting codes after the user continues

The `prompt` can be formatted with special formatting codes.
For more detailed information about formatting codes, see the [`xx_format_codes` documentation](https://github.com/XulbuX/PythonLibraryXulbuX/wiki/xx_format_codes).<br>
**Params:**
- <code>prompt: *object*</code> the prompt to print before the input
- <code>start: *str* = ""</code> the string to print before the input
- <code>end: *str* = "\n"</code> the string to print after the input
- <code>default_color: Optional[Rgba | Hexa] = COLOR.cyan</code> the default color of the input
- <code>allowed_chars: *str* = CHARS.all</code> the allowed text characters the user can type (*default is all characters*)
- <code>min_length: Optional[*int*] = None</code> the minimum length of the user's input (*user can not confirm the input before this length is reached*)
- <code>max_length: Optional[*int*] = None</code> the maximum length of the user's input (*user cannot keep on writing if this length is reached*)
- <code>mask_char: Optional[*str*] = None</code> the mask character to hide the user's input
- <code>reset_ansi: *bool* = True</code> whether to reset the ANSI formatting codes after the user continues

**Returns:** the user's entry as a string

<br>

### `pwd_input()`

This method works the same as [`Console.restricted_input()`](#restricted_input), but it always hides the user's input.<br>
**Params:**
- <code>prompt: *object*</code> the prompt to print before the input
- <code>start: *str* = ""</code> the string to print before the input
- <code>end: *str* = "\n"</code> the string to print after the input
- <code>default_color: Optional[Rgba | Hexa] = COLOR.cyan</code> the default color of the input
- <code>allowed_chars: *str* = CHARS.all</code> the allowed text characters the user can type (*default is all characters*)
- <code>min_length: Optional[*int*] = None</code> the minimum length of the user's input (*user can not confirm the input before this length is reached*)
- <code>max_length: Optional[*int*] = None</code> the maximum length of the user's input (*user cannot keep on writing if this length is reached*)
- <code>reset_ansi: *bool* = True</code> whether to reset the ANSI formatting codes after the user continues

**Returns:** the user's entry as a string
