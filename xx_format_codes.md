# `FormatCodes`
This class includes methods to transform custom formatting codes to ANSI and use them for pretty console output.<br>

<br>

## The Custom Formatting Codes

How to change the text style and color? This is what it could look like, using this module:
```regex
This is plain text, [b|u|BR:blue](this is text that is bright blue, bold and and is even underlined,)\n
[#000|BG:#F67](this is text in black with a red background) and this is the ([i](boring)) plain text again.
```
This above shown string with formatting would look like this, when output into the console, using the methods in this module:

![pretty print example](img/pretty-print-example.png)

⇾ Instead of writing the formats all separate `[x][y][z]` you can join them like this `[x|y|z]`

--------------------
**Auto Resetting**

You can automatically reset a certain format, behind text like shown in the following example:
```regex
This is normal text [b](which is bold now) but now it was automatically reset to normal.
```
This will only reset formats, that have a [specific reset](#formatcodes-specificreset) listed below. Colors and BG-colors won't be reset.
This is what will happen, if you use it with a color-format:
```regex
[cyan]This is cyan text [b](which is bold now.) Now it's not bold any more but still cyan.
```
If you want to ignore the `()` brackets you can put a `\\` or `/` between:
```regex
[cyan]This is cyan text [b]/(which is bold now.) And now it is still bold and cyan.
```
⇾ To see these examples in action, you can put them into the `FormatCodes.print()` function.

-----------------------------------
**All possible formatting codes**

- **RGB colors:**<br>
  Change the text color directly with an RGB color inside the square brackets. (*With or without* `rgb()` *brackets doesn't matter.*)<br>
  Examples:
  - `[rgb(115, 117, 255)]`
  - `[(255, 0, 136)]`
  - `[255, 0, 136]`
- **HEX colors:**<br>
  Change the text color directly with a HEX color inside the square brackets. (*If* `RGB`  *or* `RRGGBB` *format is used and if there's a leading* `#` *doesn't matter.*)<br>
  Examples:
  - `[#7788FF]`
  - `[7788FF]`
  - `[#78F]`
  - `[78F]`
- **background RGB / HEX colors:**<br>
  Change the background color directly with an RGB or HEX color inside the square brackets, using the `background:` `BG:` prefix. (*Same RGB / HEX format rules as for text color.*)<br>
  Examples:
  - `[background:rgb(115, 117, 255)]`
  - `[BG:(255, 0, 136)]`
  - `[background:#7788FF]`
  - `[BG:#78F]`
- **<span id="formatcodes-standardconsolecolors">standard console colors:</span>**<br>
  Change the text color to one of the standard console colors by just writing the color name in the square brackets.
  - `[black]`
  - `[red]`
  - `[green]`
  - `[yellow]`
  - `[blue]`
  - `[magenta]`
  - `[cyan]`
  - `[white]`
- **bright console colors:**<br>
  Use the prefix `bright:` `BR:` to use the bright variant of the standard console color.<br>
  Examples:
  - `[bright:black]` `[BR:black]`
  - `[bright:red]` `[BR:red]`
  - ...
- **Background console colors:**<br>
  Use the prefix `background:` `BG:` to set the background to a standard console color. (*Not all consoles support bright standard colors.*)<br>
  Examples:
  - `[background:black]` `[BG:black]`
  - `[background:red]` `[BG:red]`
  - ...
- **Bright background console colors:**<br>
  Combine the prefixes `background:` / `BG:` and `bright:` / `BR:` to set the background to a bright console color. (*The order of the prefixes doesn't matter.*)<br>
  Examples:
  - `[background:bright:black]` `[BG:BR:black]`
  - `[background:bright:red]` `[BG:BR:red]`
  - ...
- **Text styles:**<br>
  Use the built in text formatting to change the style of the text. There's long and short forms of each format. (*Not all consoles support all text styles.*)
  - `[bold]` `[b]`
  - `[dim]`
  - `[italic]` `[i]`
  - `[underline]` `[u]`
  - `[inverse]` `[invert]` `[in]`
  - `[hidden]` `[hide]` `[h]`
  - `[strikethrough]` `[s]`
  - `[double-underline]` `[du]`
- **<span id="formatcodes-specificreset">Specific reset:</span>**<br>
  Use these reset codes to remove a specific style, color or background. Again, there are long and short forms of each reset code.
  - `[_bold]` `[_b]`
  - `[_dim]`
  - `[_italic]` `[_i]`
  - `[_underline]` `[_u]`
  - `[_inverse]` `[_invert]` `[_in]`
  - `[_hidden]` `[_hide]` `[_h]`
  - `[_strikethrough]` `[_s]`
  - `[_double-underline]` `[_du]`
  - `[_color]` `[_c]`
  - `[_background]` `[_bg]`
- **Total reset:**<br>
  This will reset all previously applied formats.
  - `[_]`

------------------------------------------------------
**Additional formatting codes when a `default_color` is set**

1. **`[*]`** resets everything, just like `[_]`, but the text-color will remain in `default_color`
2. **`[*color]`** will reset the text-color, just like `[_color]`, but then also make it `default_color`
3. **`[default]`** will just color the text in `default_color`
4. **`[background:default]` `[BG:default]`** will color the background in `default_color`

Unlike the [standard console colors](#formatcodes-standardconsolecolors), the default color can be changed by using the following modifiers:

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
