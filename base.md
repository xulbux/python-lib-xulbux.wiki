# `consts`

This module contains constant values used throughout the library.

<br>

## `COLOR`

This class provides hexadecimal color constants as strings.

| Constant     | Color                                                                  |
| :----------- | :--------------------------------------------------------------------: |
| `WHITE`      | ![](https://img.shields.io/badge/%23F1F2FF-F1F2FF?style=for-the-badge) |
| `LIGHT_GRAY` | ![](https://img.shields.io/badge/%23B6B7C0-B6B7C0?style=for-the-badge) |
| `GRAY`       | ![](https://img.shields.io/badge/%237B7C8D-7B7C8D?style=for-the-badge) |
| `DARK_GRAY`  | ![](https://img.shields.io/badge/%2367686C-67686C?style=for-the-badge) |
| `BLACK`      | ![](https://img.shields.io/badge/%23202125-202125?style=for-the-badge) |
| `RED`        | ![](https://img.shields.io/badge/%23FF606A-FF606A?style=for-the-badge) |
| `CORAL`      | ![](https://img.shields.io/badge/%23FF7069-FF7069?style=for-the-badge) |
| `ORANGE`     | ![](https://img.shields.io/badge/%23FF876A-FF876A?style=for-the-badge) |
| `TANGERINE`  | ![](https://img.shields.io/badge/%23FF9962-FF9962?style=for-the-badge) |
| `GOLD`       | ![](https://img.shields.io/badge/%23FFAF60-FFAF60?style=for-the-badge) |
| `YELLOW`     | ![](https://img.shields.io/badge/%23FFD260-FFD260?style=for-the-badge) |
| `LIME`       | ![](https://img.shields.io/badge/%23C9F16E-C9F16E?style=for-the-badge) |
| `GREEN`      | ![](https://img.shields.io/badge/%237EE787-7EE787?style=for-the-badge) |
| `NEON_GREEN` | ![](https://img.shields.io/badge/%234CFF85-4CFF85?style=for-the-badge) |
| `TEAL`       | ![](https://img.shields.io/badge/%2350EAAF-50EAAF?style=for-the-badge) |
| `CYAN`       | ![](https://img.shields.io/badge/%233EDEE6-3EDEE6?style=for-the-badge) |
| `ICE`        | ![](https://img.shields.io/badge/%2377DBEF-77DBEF?style=for-the-badge) |
| `LIGHT_BLUE` | ![](https://img.shields.io/badge/%2360AAFF-60AAFF?style=for-the-badge) |
| `BLUE`       | ![](https://img.shields.io/badge/%238085FF-8085FF?style=for-the-badge) |
| `LAVENDER`   | ![](https://img.shields.io/badge/%239B7DFF-9B7DFF?style=for-the-badge) |
| `PURPLE`     | ![](https://img.shields.io/badge/%23AD68FF-AD68FF?style=for-the-badge) |
| `MAGENTA`    | ![](https://img.shields.io/badge/%23C860FF-C860FF?style=for-the-badge) |
| `PINK`       | ![](https://img.shields.io/badge/%23F162EF-F162EF?style=for-the-badge) |
| `ROSE`       | ![](https://img.shields.io/badge/%23FF609F-FF609F?style=for-the-badge) |

<br>

## `CHARS`

This class provides character set constants for text validation and filtering.

| Constant                 | Description                                                                |
| :----------------------- | :------------------------------------------------------------------------- |
| `ALL`                    | Sentinel value indicating all characters are allowed.                      |
| `DIGITS`                 | Numeric digits: `0`-`9`                                                    |
| `FLOAT_DIGITS`           | Numeric digits with decimal point: `0`-`9` and `.`                         |
| `HEX_DIGITS`             | Hexadecimal digits: `0`-`9`, `a`-`f`, `A`-`F`, and `#`                     |
| `LOWERCASE`              | Lowercase ASCII letters: `a`-`z`                                           |
| `LOWERCASE_EXTENDED`     | Lowercase ASCII letters with diacritic marks                               |
| `UPPERCASE`              | Uppercase ASCII letters: `A`-`Z`                                           |
| `UPPERCASE_EXTENDED`     | Uppercase ASCII letters with diacritic marks                               |
| `LETTERS`                | All ASCII letters: `a`-`z` and `A`-`Z`                                     |
| `LETTERS_EXTENDED`       | All ASCII letters with diacritic marks                                     |
| `SPECIAL_ASCII`          | Standard ASCII special characters and symbols                              |
| `SPECIAL_ASCII_EXTENDED` | Standard and extended ASCII special characters                             |
| `STANDARD_ASCII`         | All standard ASCII characters (*letters, digits, and symbols*)             |
| `FULL_ASCII`             | Complete ASCII character set including extended characters                 |


<br>

## `ANSI`

This class provides constants and utilities for working with ANSI escape code sequences.

| Constant       | Description                                   |
| :------------- | :-------------------------------------------- |
| `CHAR_ESCAPED` | Printable ANSI escape character.              |
| `CHAR`         | ANSI escape character.                        |
| `START`        | Start of an ANSI escape sequence.             |
| `SEP`          | Separator between ANSI escape sequence parts. |
| `END`          | End of an ANSI escape sequence.               |

<br>

### `seq`

Generates an ANSI escape sequence with the specified number of placeholders.<br>
**Param:** <code>placeholders: *int* = 1</code> number of placeholder parts in the sequence<br>
**Returns:** formattable ANSI escape sequence string

### `SEQ_COLOR`

ANSI escape sequence with three placeholders for setting the RGB text color.
<code>FormattableString</code>

### `SEQ_BG_COLOR`

ANSI escape sequence with three placeholders for setting the RGB background color.
<code>FormattableString</code>

<br>

### `COLOR_MAP`

Set containing all standard terminal color names:<br>
<code>*set*[*str*]</code>

### `COLOR_VARIANTS_MAP`

Set containing all color variants that can be used in formatting:<br>
<code>*set*[*str*]</code>

### `CODES_MAP`

Dictionary mapping format keys to their corresponding ANSI code numbers:<br>
<code>*dict*[*str* | *tuple*[*str*, ...], *int*]</code>


<br>
<br>
<br>
<br>


# `decorators`

This module contains custom decorators used throughout the library.

<br>

## `@mypyc_attr`

A custom decorator that wraps `mypy_extensions.mypyc_attr` when available,
or acts as a no-op decorator when `mypy_extensions` is not installed.<br>
This allows the use of `mypyc` compilation hints for compiling without making
`mypy_extensions` a required dependency.<br>
**Params:**
-   <code>\*\*kwargs: *Any*</code> keyword arguments to pass to `mypy_extensions.mypyc_attr` if available


<br>
<br>
<br>
<br>


# `exceptions`

This module contains all custom exception classes used throughout the library.

<br>

## `SameContentFileExistsError`

Raised when attempting to create a file that already exists with identical content.

<br>

## `PathNotFoundError`

Raised when a file system path does not exist or cannot be accessed.


<br>
<br>
<br>
<br>


# `types`

This module contains all custom type definitions used throughout the library.

<br>

## Annotated Types

### `Int_0_100`

Integer constrained to the range [0, 100] inclusive.

### `Int_0_255`

Integer constrained to the range [0, 255] inclusive.

### `Int_0_360`

Integer constrained to the range [0, 360] inclusive.

### `Float_0_1`

Float constrained to the range [0.0, 1.0] inclusive.

<br>

## `FormattableString`

String made to be formatted with the `.format()` method.

<br>

## TypeAliases

### `PathsList`

Union of all supported list types for a list of paths.

### `DataObj`

Union of supported data structures used in the `data` module.

### `DataObjTT`

Tuple of supported data structures used in the `data` module.

### `IndexIterable`

Union of all iterable types that support indexing operations.

### `IndexIterableTT`

Tuple of all iterable types that support indexing operations.

<br>

### `Rgba`

Matches all supported RGBA color value formats.

### `Hsla`

Matches all supported HSLA color value formats.

### `Hexa`

Matches all supported hexadecimal color value formats.

<br>

### `AnyRgba`

Generic type alias for RGBA color values in any supported format (*type checking disabled*).

### `AnyHsla`

Generic type alias for HSLA color values in any supported format (*type checking disabled*).

### `AnyHexa`

Generic type alias for hexadecimal color values in any supported format (*type checking disabled*).

<br>

### `ArgParseConfig`

Matches the command-line-parsing configuration of a single argument.

### `ArgParseConfigs`

Matches the command-line-parsing configurations of multiple arguments, packed in a dictionary.

<br>

## TypedDicts

### `ArgConfigWithDefault`

Configuration schema for a flagged command-line argument that has a specified default value.

### `ArgData`

Schema for the resulting data of parsing a single command-line argument.

<br>

### `MissingLibsMsgs`

Configuration schema for custom messages in `System.check_libs()` when checking library dependencies.

<br>

## Protocols

### `ProgressUpdater`

Protocol for the progress updater function returned by `ProgressBar.progress_context()`.
