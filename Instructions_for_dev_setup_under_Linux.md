## Modern setup for CMake
As of version 4.0.0, the project has migrated to CMake.

1. From the source code tree, you need to open 2 projects in QtCreater:
   - `SQLiteStudio3/CMakeLists.txt`
   - `Plugins/CMakeLists.txt`
2. Go to "Projects" page in QtCreator to configure building:
   - For `SQLiteStudio3` project you need to:
      - go through available CMake options for the project and enable at least following:
         - [x] `WITH_PORTABLE`
         - [x] `WITH_CLI`
         - [x] `WITH_GUI`
         - [x] `WITH_UPDATER`
         - [x] `WITH_TESTS`
      - ...then modify `CMAKE_INSTALL_PREFIX` option have some **desired installation dir**, where both app binaries and plugin binaries will be stored
      - then add 1 extra build step: `cmake --install .`
      - switch to "Running settings" tab and there:
         - add new config, using "custom executable" and point to your `desired installation dir/sqlitestudio`
         - expand "environment" panel, find `LD_LIBRARY_PATH` and add **desired installation dir** to it and also **Qt's lib dir**.
   - For `Plugins` project you need to:
      - go through available CMake options for the project and enable at least following:
         - [x] `WITH_ALL_PLUGINS`
         - [x] `WITH_DYNAMIC_PYTHON`
         - [x] `WITH_PORTABLE`
      - ...then modify `CMAKE_INSTALL_PREFIX` option have some **desired installation dir**, where both app binaries and plugin binaries 
      - then add 1 extra build step: `cmake --install .`

## Legacy setup for QMake (pre-4.0.0)

### Initial project configuration in QtCreator

Let's assume that you have "SQLiteStudio3" project placed in `/home/user/projects/sqlitestudio`.

Open SQLiteStudio.pro file from the application source code (do it by right-clicking on the projects list area and selecting "**Load Project**", note that you need to have **qmake projects plugin loaded in QtCreator**). QtCreator will ask you to "configure" the project. There is only one important thing to do - define the build path (you need to expand the "Details"). Set it to the following (for both Debug and Release configurations):

    /home/user/projects/sqlitestudio/output/build

### Plugin projects

It's very similar to how it was for the main project. Just open plugin's \*.pro file and setup the build path.

For [Plugins](Plugins "wikilink") aggregated plugins project it will be:

    /home/user/projects/sqlitestudio/output/build/Plugins

For any external plugin that you want to compile (that is outside of [Plugins](Plugins "wikilink") project), it will be similar:

    /home/user/projects/sqlitestudio/output/build/YourPluginName

and so on...

### Summary

Output executables and plugins will be placed in:

    /home/user/projects/sqlitestudio/output/SQLiteStudio

That's it. You can compile project, then compile plugins (that's the dependency order), write some code and recompile it. In case of problems, ask on [forum](http://forum.sqlitestudio.pl/viewforum.php?f=13).

### Optional steps

#### Multiple CPUs

If you have multiple CPU cores, you might want to use them for faster compilation. In QtCreator, in "Projects" mode there is a "make" step for build. Expand this step for details and add command line argument for it:

    -j 4

The number reflects number of CPU cores that will be used.

#### Unit tests

[Unit tests](http://en.wikipedia.org/wiki/Unit_testing) are disabled by default. If you want to enable that sub-project, you need to go to "Projects" mode, find "qmake" additional arguments and add:

    "DEFINES += tests"

After QtCreator refreshes new project settings (after couple of seconds) you should see unit tests as a Run targets.