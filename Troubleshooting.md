Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `tw.py` starts.** The Python is older than 3.9. Install a newer one.
- **`No such file or directory` for `tw.py`.** Give the full path to the script inside the plugin folder, or `cd` to that folder first.
- **Verdicts land in the wrong place.** The record lives in `TASTEWRIGHT_HOME`, default `~/.tastewright`. Run `python tw.py where` to see the folder in use.
