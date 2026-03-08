# Modern instructions (version 4.0.0 onwards)

```
mkdir /tmp/build
mkdir /tmp/build/app
mkdir /tmp/build/plugins

cd /tmp/build/app
cmake path/to/sourcecode/SQLiteStudio3
cmake --build .
cmake --install .

cd /tmp/build/plugins
cmake path/to/sourcecode/Plugins
cmake --build .
cmake --install .
```

### Available CMake options

These are some notable options (used for official builds) that you can pass to the initial `cmake` call (the one where you pass path to `SQLiteStudio3` or `Plugins` directory):
- `-DCMAKE_INSTALL_PREFIX=/your/desired/installation/path` (both cmake projects)
- `-DWITH_PORTABLE=1` (both cmake projects)
- `-DWITH_UPDATER=1` (core app only)
- `-DWITH_ALL_PLUGINS=1` (plugins only)
- `-DWITH_DYNAMIC_PYTHON=1` (plugins only)

For full list of options use `cmake -LH` against respective project (`SQLiteStudio3` or `Plugins`)

### For Qt-provided binaries
If you want to build againts a non-default Qt (not the one from your Linux), then assuming `$QT_DIR` points to directory, which has `$QT_DIR/cmake` subdirectory with all Qt `*.cmake` files, just add: `-DCMAKE_PREFIX_PATH=$QT_DIR` to both `cmake` calls.

### Need help?
**You can always ask for help at [discussions](https://github.com/pawelsalawa/sqlitestudio/discussions).**

You may also refer to how the GitHub Actions are configured to build SQLiteStudio:
https://github.com/pawelsalawa/sqlitestudio/tree/master/.github/workflows

# Legacy instruction (pre-4.0.0)

<details>
<summary>Click to expand</summary>

Articles per platform:
-   [Instructions for compilation under Linux](Instructions_for_compilation_under_Linux "wikilink")
-   [Instructions for compilation under Windows](Instructions_for_compilation_under_Windows "wikilink")
-   [Instructions for compilation under MacOSX](Instructions_for_compilation_under_MacOSX "wikilink")
</details>