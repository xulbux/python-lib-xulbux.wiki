# `FormatCodes`
This class includes methods to transform custom formatting codes to ANSI and use them for pretty console output.<br>

<br>

## The Custom Formatting Codes

How to change the text format and color?
Example string with formatting codes:
```regex
[bold]This is bold text, [#F08]which is pink now [black|BG:#FF0088] and now it changed to
black with a pink background. [_]And this is the boring text, where everything is reset.
```
⇾ Instead of writing the formats all separate `[…][…][…]` you can join them like this `[…|…|…]`

---
**Auto Resetting:**

You can automatically reset a certain format, behind text like shown in the following example:
```regex
This is normal text [b](which is bold now) but now it was automatically reset to normal.
```
This will only reset formats, that have a [specific reset](#formatcodes-thecustomformattingcodes-specificreset) listed below. Colors and BG-colors won't be reset.
This is what will happen, if you use it with a color-format:
```regex
[cyan]This is cyan text [b](which is bold now.) Now it's not bold any more but still cyan.
```
If you want to ignore the `()` brackets you can put a `\\` or `/` between:
```regex
[cyan]This is cyan text [b]/(which is bold now.) And now it is still bold and cyan.
```
⇾ To see these examples in action, you can put them into the `FormatCodes.print()` function.

---
**All possible formatting codes:**
- HEX colors:  `[#F08]` or `[#FF0088]` (with or without leading #)
- RGB colors:  `[rgb(255, 0, 136)]` (with or without rgb-bracket)
- background colors:  `[BG:#F08]`
- <span id="formatcodes-thecustomformattingcodes-standardcmdcolors">standard cmd colors:</span>
  - `[black]`
  - `[red]`
  - `[green]`
  - `[yellow]`
  - `[blue]`
  - `[magenta]`
  - `[cyan]`
  - `[white]`
- bright cmd colors:<br>
  Use the prefix `bright:` or `br:` to make a standard cmd color bright. For example:
  - `[bright:black]` or `[br:black]`
  - `[bright:red]` or `[br:red]`
  - ...
- background cmd colors:<br>
  Use the prefix `background:` or `bg:` to set the background to a standard cmd color. For example:
  - `[background:black]` or `[bg:black]`
  - `[background:red]` or `[bg:red]`

- bright background cmd colors: `[BG:bright:black]` or `[BG:br:black]`, `[BG:bright:red]` or `[BG:br:red]`, ...
  ⇾ The order of `BG:` and `bright:` or `br:` does not matter.
- text formats:
  - `[bold]` or `[b]`
  - `[dim]`
  - `[italic]` or `[i]`
  - `[underline]` or `[u]`
  - `[inverse]`, `[invert]` or `[in]`
  - `[hidden]`, `[hide]` or `[h]`
  - `[strikethrough]` or `[s]`
  - `[double-underline]` or `[du]`
- <span id="formatcodes-thecustomformattingcodes-specificreset">specific reset:</span>
  - `[_bold]` or `[_b]`
  - `[_dim]`
  - `[_italic]` or `[_i]`
  - `[_underline]` or `[_u]`
  - `[_inverse]`, `[_invert]` or `[_in]`
  - `[_hidden]`, `[_hide]` or `[_h]`
  - `[_strikethrough]` or `[_s]`
  - `[_double-underline]` or `[_du]`
  - `[_color]` or `[_c]`
  - `[_background]` or `[_bg]`
- total reset:
  - `[_]`

---
**Additional formats when a `default_color` is set:**

1. **`[*]`** resets everything, just like `[_]`, but the text-color will remain in `default_color`
2. **`[*color]`** will reset the text-color, just like `[_color]`, but then also make it `default_color`
3. **`[default]`** will just color the text in `default_color`
4. **`[BG:default]`** will color the background in `default_color`

Unlike the [standard CMD colors](#formatcodes-thecustomformattingcodes-standardcmdcolors), the default color can be changed by using the following modifiers:

- **`[l]`** will lighten the `default_color` text by `brightness_steps`%
- **`[ll]`** will lighten the `default_color` text by `2 × brightness_steps`%
- **`[lll]`** will lighten the `default_color` text by `3 × brightness_steps`%
- ... etc. Same thing for darkening:
- **`[d]`** will darken the `default_color` text by `brightness_steps`%
- **`[dd]`** will darken the `default_color` text by `2 × brightness_steps`%
- **`[ddd]`** will darken the `default_color` text by `3 × brightness_steps`%
- ... etc.
Per default, you can also use `+` and `-` to get lighter and darker `default_color` versions.

<br>

### `print()`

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
