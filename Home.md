
# pyexecutable API Documentation

pyexecutable is a Python wrapper around PyInstaller that allows you to programmatically generate executables from Python scripts. This package is especially useful for automating the process of packaging Python scripts into standalone executables.

GitHub: [its-me-abi/pyexecutable](https://github.com/its-me-abi/pyexecutable)

## Installation

```bash
pip install pyexecutable_gen

```

## Usage

### Main Class: `builder`

The core functionality is encapsulated in the `builder` class.

#### Example

```python
from pyexecutable_gen import builder

b = builder('your_script.py')
b.set_name('my_executable')
b.set_icon('icon.ico')
b.set_data_folders('src_folder', 'dest_folder')
b.set_hidden_import('some_module')
b.set_onedir(True)             # Build as directory instead of single file
b.set_console(False)           # Hide console window
b.set_clean(True)              # Clean build folders before build
b.set_loglevel('DEBUG')        # Set PyInstaller log level
b.set_extra_args(['--additional-arg'])
b.set_collect_all('your_package')
cmd = b.get_full_command_list()
print(cmd)
```

#### `builder` Constructor

```python
builder(
    script_path,          # Path to the main Python script
    dist_path="./dist",   # Output directory for built executables
    build_path="./build"  # Build work directory
)
```

### Key Methods

#### `set_name(val)`
Set the name of the output executable.

#### `set_confirm(val)`
Enable or disable the confirmation step (`--noconfirm`).

#### `set_console(val)`
Enable or disable the console window (`--noconsole`).

#### `set_icon(val)`
Set the application icon file path (`.ico`).

#### `set_hidden_import(name)`
Add a hidden import module (`--hidden-import`).

#### `get_hidden_Import() → list`
Return a list of all hidden imports in PyInstaller format.

#### `set_onedir(val)`
Enable onedir mode (`--onedir`).

#### `set_onefile(val)`
Enable onefile mode (`--onefile`).

#### `set_loglevel(args)`
Set the PyInstaller log level (`--log-level`).

#### `set_clean(args)`
Enable or disable cleaning of PyInstaller cache (`--clean`).

#### `set_extra_args(args)`
Add a list of extra PyInstaller arguments.

#### `set_data_folders(src, dest)`
Add a data folder to be bundled (`--add-data=src:dest` or `--add-data=src;dest` on Windows).

#### `get_data_folders() → list`
Return formatted `--add-data` arguments.

#### `get_logLevel() → list`
Return the PyInstaller log level argument.

#### `set_collect_all(packagename)`
Include all data files from a specific package (`--collect-all`).

#### `get_collect_all() → list`
Return all `--collect-all` arguments.

---

### Build and Path Utilities

#### `get_full_command_list() → list`
Return the full PyInstaller command list as a list of strings.

#### `get_executable_path() → str`
Return the full path of the resulting executable file.

#### `get_executable_data_folder() → Path`
Return the `_internal` folder location when in `--onedir` mode.

#### `build_executable() → bool`
Execute PyInstaller with the built command. Returns `True` if successful.

---
#### Internal Methods

- `get_data_folders()`: Build the data folder arguments (platform-aware separator).
- `get_hidden_Import()`: Build hidden-import PyInstaller arguments.
- `get_logLevel()`: Build the log level argument.
- `get_collect_all()`: Build the collect-all arguments.

