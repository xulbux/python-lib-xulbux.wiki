# `rgba()`

This class is an RGB/RGBA color object that includes a bunch of methods to manipulate the color.<br>
**Params:**
-   <code>r: *int*</code> the red channel value in range [0, 255] inclusive<br>
-   <code>g: *int*</code> the green channel value in range [0, 255] inclusive<br>
-   <code>b: *int*</code> the blue channel value in range [0, 255] inclusive<br>
-   <code>a: *Optional*[*float*] = None</code> the alpha channel value in range [0.0, 1.0] inclusive (*or* `None` *for no alpha channel*)

```python
rgba(
    r: int,
    g: int,
    b: int,
    a: Optional[float] = None
)
```

The `rgba()` color object can be treated like a list/tuple with the items:<br>
`0` = red channel value<br>
`1` = green channel value<br>
`2` = blue channel value<br>
`3` = alpha channel value (*only if the color has an alpha channel*)

If the `rgba()` color object is treated like a string, it will be the color in the format:<br>
`(R, G, B)` if the color has no alpha channel<br>
`(R, G, B, A)` if the color has an alpha channel

<br>

### `.dict()`

This method will get the color components as a dictionary with keys `'r'`, `'g'`, `'b'` and optionally `'a'`.<br>
**Params:** *no parameters*<br>
**Returns:** the color as a dictionary:

```python
{
    'r': red,
    'g': green,
    'b': blue,
    'a': alpha,  # ONLY IF THE COLOR HAS AN ALPHA CHANNEL
}
```

<br>

### `.values()`

This method will get the color components as separate values `R`, `G`, `B` and optionally `A`.<br>
**Params:** *no parameters*<br>
**Returns:** the color as a tuple `(R, G, B,)` if the color has no alpha channel, else `(R, G, B, A,)`

<br>

### `.to_hsla()`

This method will convert the current color to a HSLA color.<br>
**Params:** *no parameters*<br>
**Returns:** the converted color as a `hsla()` color object

<br>

### `.to_hexa()`

This method will convert the current color to a HEXA color.<br>
**Params:** *no parameters*<br>
**Returns:** the converted color as a `hexa()` color object

<br>

### `.has_alpha()`

This method will check if the current color has an alpha channel.<br>
**Params:** *no parameters*<br>
**Returns:** `True` if the color has an alpha channel, `False` otherwise

<br>

### `.lighten()`

This method will create a lighter version of the current color.<br>
**Param:** <code>amount: *float*</code> the amount to lighten the color by (`0.0`-`1.0`)<br>
**Returns:** the lightened `rgba()` color object

<br>

### `.darken()`

This method will create a darker version of the current color.<br>
**Param:** <code>amount: *float*</code> the amount to darken the color by (`0.0`-`1.0`)<br>
**Returns:** the darkened `rgba()` color object

<br>

### `.saturate()`

This method will increase the saturation of the current color.<br>
**Param:** <code>amount: *float*</code> the amount to saturate the color by (`0.0`-`1.0`)<br>
**Returns:** the saturated `rgba()` color object

<br>

### `.desaturate()`

This method will decrease the saturation of the current color.<br>
**Param:** <code>amount: *float*</code> the amount to desaturate the color by (`0.0`-`1.0`)<br>
**Returns:** the desaturated `rgba()` color object

<br>

### `.rotate()`

This method will rotate the hue of the current color.<br>
**Param:** <code>degrees: *int*</code> the amount to rotate the hue by (`0`-`360`)<br>
**Returns:** the rotated `rgba()` color object

<br>

### `.invert()`

This method will get the inverse color of the current color.<br>
**Param:** <code>invert_alpha: *bool* = False</code> whether to invert the alpha channel as well or not<br>
**Returns:** the inverse `rgba()` color object

<br>

### `.grayscale()`

This method will convert the current color to grayscale (*using the luminance formula*).<br>
**Param:** <code>method: *str* = "wcag2"</code> the luminance calculation method to use (*see [Luminance Method](#method)*)<br>
**Returns:** the grayscale `rgba()` color object

<br>

### `.blend()`

This method will blend (*additive*) the current color with another color.<br>
**Params:**
-   <code>other: *Rgba*</code> the color to blend with
-   <code>ratio: *float* = 0.5</code> the weight of each color when blending (`0.0`-`1.0`)
-   <code>additive_alpha: *bool* = False</code> whether to blend the alpha channels additively as well or not

**Returns:** the blended `rgba()` color

#### Ratio Example:

If `ratio` is `0.0` it means 100% of the current color and 0% of the `other` color (2:0 *mixture*)<br>
If `ratio` is `0.5` it means 50% of both colors (1:1 mixture)<br>
If `ratio` is `1.0` it means 0% of the current color and 100% of the `other` color (0:2 *mixture*)

<br>

### `.is_dark()`

This method will confirm if the current color is considered dark (*lightness < 50%*).<br>
**Params:** *no parameters*<br>
**Returns:** `True` if the color is considered dark, `False` otherwise

<br>

### `.is_light()`

This method will confirm if the current color is considered light (*lightness >= 50%*).<br>
**Params:** *no parameters*<br>
**Returns:** `True` if the color is considered light, `False` otherwise

<br>

### `.is_grayscale()`

This method will confirm if the current color is grayscale (`R` *=* `G` *=* `B`).<br>
**Params:** *no parameters*<br>
**Returns:** `True` if the color is grayscale, `False` otherwise

<br>

### `.is_opaque()`

This method will confirm if the current color has no transparency (*alpha =* `1.0` *or no alpha channel*).<br>
**Params:** *no parameters*<br>
**Returns:** `True` if the color is opaque, `False` otherwise

<br>

### `.with_alpha()`

This method will create a new color with different alpha.<br>
**Param:** <code>alpha: *float*</code> the new alpha value (`0.0`-`1.0`)<br>
**Returns:** the `rgba()` color object with the new alpha channel value

<br>

### `.complementary()`

This method will get the complementary color of the current color (*180 degrees on the color wheel*).<br>
**Params:** *no parameters*<br>
**Returns:** the complementary `rgba()` color object

<br>
<br>

# `hsla()`

This class is a HSL/HSLA color object that includes a bunch of methods to manipulate the color.<br>
**Params:**
-   <code>h: *int*</code> the hue channel value in range [0, 360] inclusive<br>
-   <code>s: *float*</code> the saturation channel value in range [0, 100] inclusive<br>
-   <code>l: *float*</code> the lightness channel value in range [0, 100] inclusive<br>
-   <code>a: *Optional*[*float*] = None</code> the alpha channel value in range [0.0, 1.0] inclusive (*or* `None` *for no alpha channel*)

```python
hsla(
    h: int,
    s: int,
    l: int,
    a: Optional[float] = None
)
```

The `hsla()` color object can be treated like a list/tuple with the items:<br>
`0` = hue channel value<br>
`1` = saturation channel value<br>
`2` = lightness channel value<br>
`3` = alpha channel value (*only if the color has an alpha channel*)

If the `hsla()` color object is treated like a string, it will be the color in the format:<br>
`(H, S, L)` if the color has no alpha channel<br>
`(H, S, L, A)` if the color has an alpha channel

<br>

### `.dict()`

This method will get the color components as a dictionary with keys `'h'`, `'s'`, `'l'` and optionally `'a'`.<br>
**Params:** *no parameters*<br>
**Returns:** the color as a dictionary:

```python
{
    'h': hue,
    's': saturation,
    'l': lightness,
    'a': alpha,  # ONLY IF THE COLOR HAS AN ALPHA CHANNEL
}
```

<br>

### `.values()`

This method will get the color components as separate values `H`, `S`, `L` and optionally `A`.<br>
**Params:** *no parameters*<br>
**Returns:** the color as a tuple `(H, S, L,)` if the color has no alpha channel, else `(H, S, L, A,)`

<br>

### `.to_rgba()`

This method will convert the current color to an RGBA color.<br>
**Params:** *no parameters*<br>
**Returns:** the converted color as a `rgba()` color object

<br>

### `.to_hexa()`

This method will convert the current color to a HEXA color.<br>
**Params:** *no parameters*<br>
**Returns:** the converted color as a `hexa()` color object

<br>

### `.has_alpha()`

This method will check if the current color has an alpha channel.<br>
**Params:** *no parameters*<br>
**Returns:** `True` if the color has an alpha channel, `False` otherwise

<br>

### `.lighten()`

This method will create a lighter version of the current color.<br>
**Param:** <code>amount: *float*</code> the amount to lighten the color by (`0.0`-`1.0`)<br>
**Returns:** the lightened `hsla()` color object

<br>

### `.darken()`

This method will create a darker version of the current color.<br>
**Param:** <code>amount: *float*</code> the amount to darken the color by (`0.0`-`1.0`)<br>
**Returns:** the darkened `hsla()` color object

<br>

### `.saturate()`

This method will increase the saturation of the current color.<br>
**Param:** <code>amount: *float*</code> the amount to saturate the color by (`0.0`-`1.0`)<br>
**Returns:** the saturated `hsla()` color object

<br>

### `.desaturate()`

This method will decrease the saturation of the current color.<br>
**Param:** <code>amount: *float*</code> the amount to desaturate the color by (`0.0`-`1.0`)<br>
**Returns:** the desaturated `hsla()` color object

<br>

### `.rotate()`

This method will rotate the hue of the current color.<br>
**Param:** <code>degrees: *int*</code> the amount to rotate the hue by (`0`-`360`)<br>
**Returns:** the rotated `hsla()` color object

<br>

### `.invert()`

This method will get the inverse color of the current color.<br>
**Param:** <code>invert_alpha: *bool* = False</code> whether to invert the alpha channel as well or not<br>
**Returns:** the inverse `hsla()` color object

<br>

### `.grayscale()`

This method will convert the current color to grayscale (*using the luminance formula*).<br>
**Param:** <code>method: *str* = "wcag2"</code> the luminance calculation method to use (*see [Luminance Method](#method)*)<br>
**Returns:** the grayscale `hsla()` color object

<br>

### `.blend()`

This method will blend (*additive*) the current color with another color.<br>
**Params:**
-   <code>other: *Rgba*</code> the color to blend with
-   <code>ratio: *float* = 0.5</code> the weight of each color when blending (`0.0`-`1.0`)
-   <code>additive_alpha: *bool* = False</code> whether to blend the alpha channels additively as well or not

**Returns:** the blended `hsla()` color

#### Ratio Example:

If `ratio` is `0.0` it means 100% of the current color and 0% of the `other` color (2:0 *mixture*)<br>
If `ratio` is `0.5` it means 50% of both colors (1:1 mixture)<br>
If `ratio` is `1.0` it means 0% of the current color and 100% of the `other` color (0:2 *mixture*)

<br>

### `.is_dark()`

This method will confirm if the current color is considered dark (*lightness < 50%*).<br>
**Params:** *no parameters*<br>
**Returns:** `True` if the color is considered dark, `False` otherwise

<br>

### `.is_light()`

This method will confirm if the current color is considered light (*lightness >= 50%*).<br>
**Params:** *no parameters*<br>
**Returns:** `True` if the color is considered light, `False` otherwise

<br>

### `.is_grayscale()`

This method will confirm if the current color is grayscale (`R` *=* `G` *=* `B`).<br>
**Params:** *no parameters*<br>
**Returns:** `True` if the color is grayscale, `False` otherwise

<br>

### `.is_opaque()`

This method will confirm if the current color has no transparency (*alpha =* `1.0` *or no alpha channel*).<br>
**Params:** *no parameters*<br>
**Returns:** `True` if the color is opaque, `False` otherwise

<br>

### `.with_alpha()`

This method will create a new color with different alpha.<br>
**Param:** <code>alpha: *float*</code> the new alpha value (`0.0`-`1.0`)<br>
**Returns:** the `hsla()` color object with the new alpha channel value

<br>

### `.complementary()`

This method will get the complementary color of the current color (*180 degrees on the color wheel*).<br>
**Params:** *no parameters*<br>
**Returns:** the complementary `hsla()` color object

<br>
<br>

# `hexa()`

This class is a HEXA color object that includes a bunch of methods to manipulate the color.<br>
**Param:** <code>color: *str* | *int*</code> the HEXA color string (*prefix optional*) or HEX integer, in [all supported formats](#all-supported-formats)

```python
hexa(
    color: str | int
)
```

The `hexa()` color object can be treated like a list/tuple with the items:<br>
`0` = red channel value<br>
`1` = green channel value<br>
`2` = blue channel value<br>
`3` = alpha channel value (*only if the color has an alpha channel*)

If the `hexa()` color object is treated like a string, it will be the color in the format:<br>
`#RRGGBB` if the color has no alpha channel<br>
`#RRGGBBAA` if the color has an alpha channel

#### All Supported Formats:

-   `RGB` short format without alpha (*only for strings*)
-   `RGBA` short format with alpha (*only for strings*)
-   `RRGGBB` long format without alpha (*for strings and HEX integers*)
-   `RRGGBBAA` long format with alpha (*for strings and HEX integers*)

A HEXA color string can have the prefixes `#` or `0x` or no prefix at all.<br>

<br>

### `.dict()`

This method will get the color components (*hexadecimal as strings*) as a dictionary with keys `'r'`, `'g'`, `'b'` and optionally `'a'`.<br>
**Returns:** the color as a dictionary:

```python
{
    'r': red_hexa,
    'g': green_hexa,
    'b': blue_hexa,
    'a': alpha,  # ONLY IF THE COLOR HAS AN ALPHA CHANNEL
}
```

<br>

### `.values()`

This method will get the color components as separate values `R`, `G`, `B` and optionally `A`.<br>
**Params:** *no parameters*<br>
**Returns:** the color as a tuple `(R, G, B,)` if the color has no alpha channel, else `(R, G, B, A,)`

<br>

### `.to_rgba()`

This method will convert the current color to an RGBA color.<br>
**Param:** <code>round_alpha: *bool*</code> whether to round the alpha channel to 2 decimals, after conversion, or not<br>
**Returns:** the converted color as a `rgba()` color object

<br>

### `.to_hsla()`

This method will convert the current color to a HSLA color.<br>
**Param:** <code>round_alpha: *bool*</code> whether to round the alpha channel to 2 decimals, after conversion, or not<br>
**Returns:** the converted color as a `hsla()` color object

<br>

### `.has_alpha()`

This method will check if the current color has an alpha channel.<br>
**Params:** *no parameters*<br>
**Returns:** `True` if the color has an alpha channel, `False` otherwise

<br>

### `.lighten()`

This method will create a lighter version of the current color.<br>
**Param:** <code>amount: *float*</code> the amount to lighten the color by (`0.0`-`1.0`)<br>
**Returns:** the lightened `hexa()` color object

<br>

### `.darken()`

This method will create a darker version of the current color.<br>
**Param:** <code>amount: *float*</code> the amount to darken the color by (`0.0`-`1.0`)<br>
**Returns:** the darkened `hexa()` color object

<br>

### `.saturate()`

This method will increase the saturation of the current color.<br>
**Param:** <code>amount: *float*</code> the amount to saturate the color by (`0.0`-`1.0`)<br>
**Returns:** the saturated `hexa()` color object

<br>

### `.desaturate()`

This method will decrease the saturation of the current color.<br>
**Param:** <code>amount: *float*</code> the amount to desaturate the color by (`0.0`-`1.0`)<br>
**Returns:** the desaturated `hexa()` color object

<br>

### `.rotate()`

This method will rotate the hue of the current color.<br>
**Param:** <code>degrees: *int*</code> the amount to rotate the hue by (`0`-`360`)<br>
**Returns:** the rotated `hexa()` color object

<br>

### `.invert()`

This method will get the inverse color of the current color.<br>
**Param:** <code>invert_alpha: *bool* = False</code> whether to invert the alpha channel as well or not<br>
**Returns:** the inverse `hexa()` color object

<br>

### `.grayscale()`

This method will convert the current color to grayscale (*using the luminance formula*).<br>
**Param:** <code>method: *str* = "wcag2"</code> the luminance calculation method to use (*see [Luminance Method](#method)*)<br>
**Returns:** the grayscale `hexa()` color object

<br>

### `.blend()`

This method will blend (*additive*) the current color with another color.<br>
**Params:**
-   <code>other: *Rgba*</code> the color to blend with
-   <code>ratio: *float* = 0.5</code> the weight of each color when blending (`0.0`-`1.0`)
-   <code>additive_alpha: *bool* = False</code> whether to blend the alpha channels additively as well or not

**Returns:** the blended `hexa()` color

#### Ratio Example:

If `ratio` is `0.0` it means 100% of the current color and 0% of the `other` color (2:0 *mixture*)<br>
If `ratio` is `0.5` it means 50% of both colors (1:1 mixture)<br>
If `ratio` is `1.0` it means 0% of the current color and 100% of the `other` color (0:2 *mixture*)

<br>

### `.is_dark()`

This method will confirm if the current color is considered dark (*lightness < 50%*).<br>
**Params:** *no parameters*<br>
**Returns:** `True` if the color is considered dark, `False` otherwise

<br>

### `.is_light()`

This method will confirm if the current color is considered light (*lightness >= 50%*).<br>
**Params:** *no parameters*<br>
**Returns:** `True` if the color is considered light, `False` otherwise

<br>

### `.is_grayscale()`

This method will confirm if the current color is grayscale (`R` *=* `G` *=* `B`).<br>
**Params:** *no parameters*<br>
**Returns:** `True` if the color is grayscale, `False` otherwise

<br>

### `.is_opaque()`

This method will confirm if the current color has no transparency (*alpha =* `1.0` *or no alpha channel*).<br>
**Params:** *no parameters*<br>
**Returns:** `True` if the color is opaque, `False` otherwise

<br>

### `.with_alpha()`

This method will create a new color with different alpha.<br>
**Param:** <code>alpha: *float*</code> the new alpha value (`0.0`-`1.0`)<br>
**Returns:** the `hexa()` color object with the new alpha channel value

<br>

### `.complementary()`

This method will get the complementary color of the current color (*180 degrees on the color wheel*).<br>
**Params:** *no parameters*<br>
**Returns:** the complementary `hexa()` color object

<br>
<br>

# `Color`

This class includes methods to work with colors in different formats.

<br>

### `is_valid_rgba()`

This method will confirm if the given color is a valid RGBA color.<br>
**Params:**
-   <code>color: *AnyRgba*</code> the color to check
-   <code>allow_alpha: *bool* = True</code> whether to allow alpha channel or not

**Returns:** `True` if the color is valid, `False` otherwise

<br>

### `is_valid_hsla()`

This method will confirm if the given color is a valid HSLA color.<br>
**Params:**
-   <code>color: *AnyHsla*</code> the color to check
-   <code>allow_alpha: *bool* = True</code> whether to allow alpha channel or not

**Returns:** `True` if the color is valid, `False` otherwise

<br>

### `is_valid_hexa()`

This method will confirm if the given color is a valid HEXA color.<br>
**Params:**
-   <code>color: *AnyHexa*</code> the color to check
-   <code>allow_alpha: *bool* = True</code> whether to allow alpha channel or not
-   <code>get_prefix: *bool* = False</code> whether to additionally return the HEX prefix if the color is valid

**Returns:**<br>
if `get_prefix` is false: `True` if the color is valid, `False` otherwise<br>
if `get_prefix` is true: `(True, <prefix>)` if the color is valid, `(False, None)` otherwise

<br>

### `is_valid()`

This method will confirm if the color is a valid RGBA, HSLA or HEXA color.<br>
**Params:**
-   <code>color: *AnyRgba* | *AnyHsla* | *AnyHexa*</code> the color to check
-   <code>allow_alpha: *bool* = True</code> whether to allow alpha channel or not

**Returns:** `True` if the color is valid, `False` otherwise

<br>

### `has_alpha()`

This method will confirm if the given color has an alpha channel.<br>
**Param:** <code>color: *Rgba* | *Hsla* | *Hexa*</code> the color to check<br>
**Returns:** `True` if the color has an alpha channel, `False` otherwise

<br>

### `to_rgba()`

This method will convert the given color to a `rgba()` color object.<br>
**Param:** <code>color: *Hsla* | *Hexa*</code> the color to convert<br>
**Returns:** the converted color as a `rgba()` color object

<br>

### `to_hsla()`

This method will convert the given color to a `hsla()` color object.<br>
**Param:** <code>color: *Rgba* | *Hexa*</code> the color to convert<br>
**Returns:** the converted color as a `hsla()` color object

<br>

### `to_hexa()`

This method will convert the given color to a `hexa()` color object.<br>
**Param:** <code>color: *Rgba* | *Hsla*</code> the color to convert<br>
**Returns:** the converted color as a `hexa()` color object

<br>

### `str_to_rgba()`

This method will try to find RGBA colors in the given string and convert them into a `rgba()` color object.<br>
**Params:**
-   <code>string: *str*</code> the string to search in
-   <code>only_first: *bool* = False</code> whether to return all found colors as a list or just one

**Returns:**<br>
If `only_first` is true: the first found color as a `rgba()` color object<br>
If `only_first` is false: all found colors as a list of `rgba()` color objects

<br>

### `str_to_hsla()`

This method will try to find HSLA colors in the given string and convert them into a `hsla()` color object.<br>
**Params:**
-   <code>string: *str*</code> the string to search in
-   <code>only_first: *bool* = False</code> whether to return all found colors as a list or just one

**Returns:**<br>
If `only_first` is true: the first found color as a `hsla()` color object<br>
If `only_first` is false: all found colors as a list of `hsla()` color objects

<br>

### `rgba_to_hex_int()`

This method will convert the given RGBA color to a HEX integer.<br>
**Params:**
-   <code>r: *int*</code> the red channel
-   <code>g: *int*</code> the green channel
-   <code>b: *int*</code> the blue channel
-   <code>a: *Optional*[*float*] = None</code> an optional alpha channel
-   <code>preserve_original: *bool* = False</code> whether to preserve the exact original color ([*not recommended setting this to true*](#preserve-original-rgba-to-hex-int))

**Returns:** the converted color as a HEX integer

#### Preserve Original (*RGBA to HEX int*):

The problem with converting to an integer is that an integer will not preserve leading zeros.

*Example:*<br>
opaque blue (*no alpha*): `0x0000FF` ⇾ is `255` as number ⇾ back to hexadecimal representation, is `0xFF`<br>
opaque black (*with alpha*): `0x000000FF` ⇾ is `255` as number ⇾ back to hexadecimal representation, is `0xFF`

Since both colors are the same number as integers, it will lead to wrong results later on (*e.g. when converting back to a color*).

To fix this, if the converted HEXA color starts with zeros, the first zero will be changed to `1`, so there's no leading zeros any more. This will change the color slightly, but almost unnoticeably.<br>
If you don't want this behavior, set the `preserve_original` param to `True`.

<br>

### `hex_int_to_rgba()`

This method will convert the given HEX integer to RGBA color channels.
**Params:**
-   <code>hex_int: *int*</code> the red channel
-   <code>preserve_original: *bool* = False</code> whether to preserve the exact original color ([*not recommended setting this to true*](#preserve-original-hex-int-to-rgba))

**Returns:** the converted RGBA color channels

#### Preserve Original (*HEX int to RGBA*):

As [explained for the method `rgba_to_hex_int()`](#preserve-original-rgba-to-hex-int), if `preserve_original` is true while converting an RGBA color to a HEX integer, if there's leading zeros, the first leading zero will be changed to `1`.

To handle this when converting back to an RGBA color, if `preserve_original` is true and the red channel is only `1`, it will be set to `0`, since it assumes that this comes from the `rgba_to_hex_int()` conversion.

<br>

### `luminance()`

This method will calculate the luminance of the given `R`, `G` and `B` values.<br>
**Params:**
-   <code>r: *int*</code> the red channel
-   <code>g: *int*</code> the green channel
-   <code>b: *int*</code> the blue channel
-   <code>output_type: *Optional*[*type*] = None</code> the type/range of the returned luminance value
-   <code>method: *Literal*["wcag2", "wcag3", "simple", "bt601"] = "wcag2"</code> the luminance calculation method to use

**Returns:**<br>
the luminance value of the given `RGB` values as:<br>
 integer in `[0, 100]` if `output_type` is `int`<br>
 float in `[0.0, 1.0]` if `output_type` is `float`<br>
 integer in `[0, 255]` if `output_type` is `None`

#### Method:

The `method` param can be set to any of the following luminance calculation methods:
-   `"wcag2"` WCAG 2.0 standard (*default and most accurate for perception*)
-   `"wcag3"` Draft WCAG 3.0 standard with improved coefficients
-   `"simple"` Simple arithmetic mean (*less accurate*)
-   `"bt601"` ITU-R BT.601 standard (*older TV standard*)

<br>

### `text_color_for_on_bg()`

This method will calculate if text should be black or white, depending on contrast to the given background color.<br>
**Param:** <code>text_bg_color: *Rgba* | *Hexa*</code> the background color to check against<br>
**Returns:**<br>
the color black or white in the format of the given background color:<br>
 `rgba()` color object if `text_bg_color` is an RGBA color<br>
 `hexa()` color object if `text_bg_color` is a HEXA color<br>
 HEX integer if `text_bg_color` is a HEX integer

<br>

### `adjust_lightness()`

This method will adjust the lightness of the given color.<br>
**Params:**
-   <code>color: *Rgba* | *Hexa*</code> the color to adjust
-   <code>lightness_change: *float*</code> the amount to adjust the lightness by, between `-1.0` (*darken by 100%*) and `1.0` (*lighten by 100%*)

**Returns:**<br>
the adjusted color as a `rgba()` color object, if the given color is an RGBA color<br>
the adjusted color as a `hexa()` color object, if the given color is a HEXA color

<br>

### `adjust_saturation()`

This method will adjust the saturation of the given color.<br>
**Params:**
-   <code>color: *Rgba* | *Hexa*</code> the color to adjust
-   <code>saturation_change: *float*</code> the amount to adjust the saturation by, between `-1.0` (*desaturate by 100%*) and `1.0` (*saturate by 100%)

**Returns:**<br>
the adjusted color as a `rgba()` color object, if the given color is an RGBA color<br>
the adjusted color as a `hexa()` color object, if the given color is a HEXA color
