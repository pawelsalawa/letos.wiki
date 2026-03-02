## Modern setup for CMake in QtCreator
As of version 4.0.0, the project has migrated to CMake.

1. From the source code tree, you need to open 2 projects in QtCreator:
   - `SQLiteStudio3/CMakeLists.txt`
   - `Plugins/CMakeLists.txt`
2. Go to "Projects" page in QtCreator to configure building:
3. For `SQLiteStudio3` project you need to:
   - go through available CMake options for the project and enable at least following:
      - [x] `WITH_CLI`
      - [x] `WITH_GUI`
      - [x] `WITH_UPDATER`
      - [x] `WITH_TESTS`
   - Do **NOT** select the portable option (it's useful for the release build, not the dev environment and it changes RPATHs):
      - [ ] `WITH_PORTABLE`
   - Set `CMAKE_INSTALL_PREFIX` to some writable directory
   - Add installation step to install the app (it won't run that installed path, but installation path is common with "Plugins" and allows linking to `libcoreSQLiteStudio.dylib` etc for the "Plugins" project)
   - Switch to "Running settings" tab and there:
      - Add `SQLITESTUDIO_PLUGINS` environment variable to building directory configured for the "Plugins" project (described in point 4).
      - Make sure that `DYLD_LIBRARY_PATH` points to:
          - `coreSQLiteStudio` directory that is inside your configured building directory, for example '$HOME/projects/sqlitestudio/output/build/coreSQLiteStudio'
          - `guiSQLiteStudio` directory that is inside your configured building directory
      - Make sure that `DYLD_FRAMEWORK_PATH` points to Qt's `lib` subdirectory, for example `$HOME/Qt/6.5.3/macos/lib`
4. For "Plugins" project you need to:
   - Go through available CMake options for the project and enable at least following:
      - [x] `WITH_ALL_PLUGINS`
      - [x] `WITH_DYNAMIC_PYTHON`
   - Do **NOT** select the portable option:
      - [ ] `WITH_PORTABLE`
   - Set `CMAKE_INSTALL_PREFIX` to exactly same directory as you did in "SQLiteStudio3" project.

## Legacy setup for QMake (pre-4.0.0)

<details>
<summary>Click to expand</summary>

### Initial project configuration in QtCreator

Let's assume that you have "SQLiteStudio3" project placed in `/home/user/projects/sqlitestudio`.

Open SQLiteStudio.pro file from the application source code (do it by right-clicking on the projects list area and selecting "**Load Project**", note that you need to have **qmake projects plugin loaded in QtCreator**). QtCreator will ask you to "configure" the project. There is only one important thing to do - define the build path (you need to expand the "Details"). Set it to the following (for both Debug and Release configurations):

    /home/user/projects/sqlitestudio/output/build

#### Additional required step

Then you need to add 1 additional step for building, which would be a call to: `make` `bundle`. If this is not performed, the application will not be runnable from QtCreator, or from anywhere else. This step fixes library dependency paths in binaries.

### Plugin projects

It's very similar to how it was for the main project. Just open plugin's \*.pro file and setup the build path.

For [Plugins](Plugins "wikilink") aggregated plugins project it will be:

    /home/user/projects/sqlitestudio/output/build/Plugins

For any external plugin that you want to compile (that is outside of [Plugins](Plugins "wikilink") project), it will be similar:

    /home/user/projects/sqlitestudio/output/build/YourPluginName

and so on...

### That's it!

Output executables and plugins will be placed in:

    /home/user/projects/sqlitestudio/output/SQLiteStudio

You can compile project, then compile plugins (that's the dependency order), write some code and recompile it. In case of problems, ask on [forum](http://forum.sqlitestudio.pl/viewforum.php?f=13).

### Optional steps

#### Multiple CPUs

If you have multiple CPU cores, you might want to use them for faster compilation. In QtCreator, in "Projects" mode there is a "make" step for build. Expand this step for details and add command line argument for it:

    -j 4

The number reflects number of CPU cores that will be used.

#### Unit tests

[Unit tests](http://en.wikipedia.org/wiki/Unit_testing) are disabled by default. If you want to enable that sub-project, you need to go to "Projects" mode, find "qmake" additional arguments and add:

    "DEFINES += tests"

After QtCreator refreshes new project settings (after couple of seconds) you should see unit tests as a Run targets.
</details>