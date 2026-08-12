# `System`

This class provides methods to interact with the underlying operating system.

<br>

### Class Properties

A class property can be accessed with <code>System.<*property_name*></code>.

-   <code>is_elevated: *bool*</code> － Whether the current process has elevated privileges or not.
-   <code>is_win: *bool*</code> － Whether the current operating system is Windows or not.
-   <code>is_linux: *bool*</code> － Whether the current operating system is Linux or not.
-   <code>is_mac: *bool*</code> － Whether the current operating system is macOS or not.
-   <code>is_unix: *bool*</code> － Whether the current operating system is a Unix-like OS (*Linux, macOS, BSD, …*) or not.
-   <code>hostname: *str*</code> － The network hostname of the current machine.
-   <code>username: *str*</code> － The name of the current user.
-   <code>os_name: *str*</code> － The name of the operating system (*e.g.* `Windows`*,* `Linux`*, …*)<br>
-   <code>os_version: *str*</code> － The version of the operating system.
-   <code>architecture: *str*</code> － The CPU architecture (*e.g.* `x86_64`*,* `ARM`*, …*).
-   <code>cpu_count: *int*</code> － The number of CPU cores available.
-   <code>python_version: *str*</code> － The version string of the currently running Python interpreter (*e.g.* `3.10.4`).

<br>

### `restart()`

This method restarts the system with some advanced options.<br>
**Params:**
-   <code>prompt: *object* = ""</code> the message to be displayed in the systems restart notification
-   <code>wait: *int* = 0</code> the time to wait until restarting in seconds
-   <code>continue_program: *bool* = False</code> whether to continue the current Python program after calling this function
-   <code>force: *bool* = False</code> whether to force a restart even if other processes are still running

**Returns:** *no return value*<br>
**Raises:**
-   `RuntimeError` if processes are still running and `force` is false
-   `NotImplementedError` if the current operating system is not supported

<br>

### `check_libs()`

This method checks if all libraries in a given list are installed and optionally installs the missing ones.<br>
**Params:**
-   <code>lib_names: *list*[*str*]</code> a list of library names to check
-   <code>install_missing: *bool* = False</code> whether to directly missing libraries will be installed automatically using pip
-   <code>missing_libs_msgs: *tuple*[*str*, *str*] = ("The following required libraries are missing:", "Do you want to install them now?")</code> two messages: the first one is displayed when missing libraries are found, the second one is the confirmation message before installing missing libraries
-   <code>confirm_install: *bool* = True</code> whether the user will be asked for confirmation before installing missing libraries

**Returns:** a list of missing libraries or `None` if all libraries are installed (*or were installed successfully*)

<br>

### `elevate()`

This method restarts the current Python script with elevated privileges and the option to pass arguments to the new process.<br>
**Params:**
-   <code>win_title: *Optional*[*str*] = None</code> the title of the window of the new process
-   <code>args: *list*[*str*] = []</code> a list of arguments to pass to the new process

**Returns:** `True` if the process was successfully restarted with elevated privileges and `False` otherwise<br>
**Raises:** `PermissionError` if the user refused to grant elevated privileges or the elevation failed for some other reason
