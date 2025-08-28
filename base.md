# `consts`

<br>

## `COLOR`

This class includes hexa color constants (*string*).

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
<br>

## `CHARS`

This class includes various text character-set constants (*string*).

| Constant                 | Description                                                                |
| :----------------------- | :------------------------------------------------------------------------- |
| `ALL`                    | Code to signal that all characters are allowed.                            |
| `DIGITS`                 | Digits: `0`-`9`                                                            |
| `FLOAT_DIGITS`           | Digits: `0`-`9` with decimal point `.`                                     |
| `HEX_DIGITS`             | Digits: `0`-`9` Letters: `a`-`f` `A`-`F` and a hashtag `#`                 |
| `LOWERCASE`              | Lowercase letters `a`-`z`                                                  |
| `LOWERCASE_EXTENDED`     | Lowercase letters `a`-`z` with all lowercase diacritic letters.            |
| `UPPERCASE`              | Uppercase letters `A`-`Z`                                                  |
| `UPPERCASE_EXTENDED`     | Uppercase letters `A`-`Z` with all uppercase diacritic letters.            |
| `LETTERS`                | Lowercase and uppercase letters `a`-`z` and `A`-`Z`                        |
| `LETTERS_EXTENDED`       | Lowercase and uppercase letters `a`-`z` `A`-`Z` and all diacritic letters. |
| `SPECIAL_ASCII`          | All ASCII special characters.                                              |
| `SPECIAL_ASCII_EXTENDED` | All ASCII special characters with the extended ASCII special characters.   |
| `STANDARD_ASCII`         | All standard ASCII characters.                                             |
| `FULL_ASCII`             | All characters in the ASCII table.                                         |

<br>
<br>

## `ANSI`

This class contains constants and methods for use of ANSI escape codes.

| Constant       | Description                                       |
| :------------- | :------------------------------------------------ |
| `ESCAPED_CHAR` | The printable ANSI escape character.              |
| `CHAR`         | The ANSI escape character.                        |
| `START`        | The start of an ANSI escape sequence.             |
| `SEP`          | The separator between ANSI escape sequence parts. |
| `END`          | The end of an ANSI escape sequence.               |

#### `COLOR_MAP`

A tuple of the default console color names:<br>
<code>tuple[*str*, ...]</code>

#### `CODES_MAP`

A dictionary of all custom format keys and their corresponding ANSI format number codes:<br>
<code>dict[*str* | tuple[*str*, ...], *int*]</code>

<br>

### `seq`

This method generates an ANSI sequence with `parts` amount of placeholders.<br>
**Param:** <code>parts: *int* = 1</code> the amount of parts that the generated formattable ANSI sequence should have.<br>
**Returns:** the generated formattable ANSI sequence
