# `Path`
This class includes methods that are really helpful when working with strings.

<br>

### Class Properties

A class property can be accessed with <code>Console.<*property name*></code>.

`w` the current console columns (*in text characters*)<br>
`h` the current console lines<br>
`wh` a tuple with the console size as <code>(*columns*, *lines*)</code><br>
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
The value of a key is a list with the possible command args to search for.

*Example:*

If we want to be able to pass a filepath, activate debugging mode and have the option for help, the `find_args` could look like this:
```python
ARGS = Console.get_args({
    "filepath": ["-f", "--file", "-p", "--path"],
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
    # FOUND ONE OF THE SPECIFIED ARGS WITH A FOLLOWING VALUE
    filepath=ArgResult(exists=True, value="/path/to/file"),
    # FOUND ONE OF THE SPECIFIED ARGS BUT NO FOLLOWING VALUE
    debug=ArgResult(exists=True, value=None),
    # DIDN'T FIND ANY OF THE SPECIFIED ARGS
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

### `is_admin()`

**Params:** *no parameters*<br>
**Returns:** `True` if the current console session is run as administrator and `False` otherwise

<br>