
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

#### Key Methods

- `set_name(val)`: Set the output executable name.
- `set_confirm(val)`: Toggle confirmation dialogs.
- `set_console(val)`: Show/hide console window.
- `set_icon(val)`: Set the path to the executable icon.
- `set_hidden_import(name)`: Add a module for PyInstaller to include.
- `set_onedir(val)`: Build as one-folder (`True`) or one-file (`False`).
- `set_loglevel(args)`: Set the PyInstaller log level.
- `set_clean(args)`: Clean build directory before building.
- `set_extra_args(args)`: Add custom arguments to PyInstaller.
- `set_data_folders(src, dest)`: Map data folders into the executable.
- `set_collect_all(packagename)`: Collect all files from a package.
- `get_full_command_list()`: Generate the full command list for PyInstaller.

#### Internal Methods

- `get_data_folders()`: Build the data folder arguments (platform-aware separator).
- `get_hidden_Import()`: Build hidden-import PyInstaller arguments.
- `get_logLevel()`: Build the log level argument.
- `get_collect_all()`: Build the collect-all arguments.

