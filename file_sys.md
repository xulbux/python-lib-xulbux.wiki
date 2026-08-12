# `FileSys`

This class provides methods to work with file and directory paths.

<br>

### Class Properties

A class property can be accessed with <code>FileSys.<*property_name*></code>.

-   <code>cwd: *Path*</code> － The path to the current working directory.
-   <code>home: *Path*</code> － The path to the current user's home directory.
-   <code>script_dir: *Path*</code> － The path to the directory of the current script.

<br>

### `extend_path()`

This method tries to resolve and extend a relative path to an absolute path.<br>
**Params:**
-   <code>rel_path: *Path* | *str*</code> the path to be extended
-   <code>search_in: *str* | *list*[*str*] = None</code> one or multiple directories to search the relative path in
-   <code>fuzzy_match: *bool* = False</code> whether to try to correct typos in the `search_in` path/s
-   <code>raise_error: *bool* = False</code> whether to raise an error if the `rel_path` couldn't be extended

**Returns:**
-   the given `rel_path` as absolute `pathlib.Path` if it was located in any of the [search directories](#search-in)
-   `None` if the `rel_path` couldn't be located in any of the [search directories](#search-in)

**Raises:** `PathNotFoundError` if the given `rel_path` is empty or couldn't be resolved (*and* `raise_error` *is true*)

#### Search in:

When the method tries to locate and extend a relative path, it first searches through the following directories:
1.  the drive root or the root directory
2.  the current working directory
3.  the script directory, where the script is running from
4.  the user's home directory
5.  the system temporary directory

If the `rel_path` wasn't found in any of those directories, the method will search in the `search_in` directory/s, which is a single or multiple absolute directory path/s.

*Example:*

```python
search_in = [
    "C:\\Users\\User\\Documents",
    "C:\\Users\\User\\Desktop",
    "D:\\other\\path\\to\\custom\\SearchDirectory"
]
```

<br>

### `extend_or_make_path()`

This method tries to locate and extend a relative path to an absolute path, and if the relative path couldn't be located, it generates a path, as if it was located.<br>
**Params:**
-   <code>rel_path: *Path* | *str*</code> the path to be extended
-   <code>search_in: *Optional*[*str* | *list*[*str*]] = None</code> one or multiple directories to search the relative path in
-   <code>prefer_script_dir: *bool* = True</code> whether to make a path that points to `rel_path` in the script directory or not (*then it points to `rel_path` in the CWD*)
-   <code>fuzzy_match: *bool* = False</code> whether to try to correct typos in the `search_in` path/s

**Returns:** the extended path as `pathlib.Path` if `rel_path` was located successfully or the generated path as `pathlib.Path` if it couldn't be located

<br>

### `remove()`

This method removes the directory or the directory's content at the specified path.<br>
**Params:**
-   <code>path: *Path* | *str*</code> the path to the directory to be removed/emptied
-   <code>only_content: *bool* = False</code> whether to remove only the directory's content

**Returns:** *no return value*
