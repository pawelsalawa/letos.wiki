## Modern setup for CMake in QtCreator
As of version 4.0.0, the project has migrated to CMake.

1. Take care of Windows prerequesieties from [here](Compiling_application_from_sources "wikilink").
2. Start configuring your QtCreator [similarly to Linux environment](Instructions_for_dev_setup_under_Linux "wikilink").
   - It's preferred to use Qt from MSYS2, including g++/clang++, CMake and Ninja tools from MSYS2 too. Configure your QtCreator to use MSYS2 toolset (either CLANG64 or MINGW64 branch of MSYS2). With Qt-provided toolset it will be difficult for cmake to find all required dependencies.
3. Point directory with `sqlite3.dll.a` using `-DCUSTOM_SQLITE=...`, which was mentioned in [prerequisities for Windows](Compiling_application_from_sources "wikilink").
4. For both `SQLiteStudio3` and `Plugins` CMake projects scroll to the build steps, where the "all" target is selected and add "install" target too. This way plugins will have common place to link against compiled core libraries and to scan for plugin by the running application.
5. In the "Running" tab add value same as for `CMAKE_INSTALL_PREFIX` to the `PATH`.
5. In the "Running" tab add variable `SQLITESTUDIO_PLUGINS` with value `CMAKE_INSTALL_PREFIX/plugins`.
6. Troubleshooting:
   - _"CMake was unable to find a build program corresponding to "MinGW Makefiles".  CMAKE_MAKE_PROGRAM is not set."_ - change `CMAKE_GENERATOR` parameter to `Ninja`

## Legacy setup for QMake (pre-4.0.0)

<details>
<summary>Click to expand</summary>

### Initial project configuration in QtCreator

Let's assume that you have "SQLiteStudio3" project placed in `C:\projects\sqlitestudio`.

Open SQLiteStudio.pro file from the application source code (do it by right-clicking on the projects list area and selecting "**Load Project**", note that you need to have **qmake projects plugin loaded in QtCreator**). QtCreator will ask you to "configure" the project. There is only one important thing to do - define the build path (you need to expand the "Details"). Set it to the following (for both Debug and Release configurations):

    C:\projects\sqlitestudio\output\build

### Plugin projects

It's very similar to how it was for the main project. Just open plugin's \*.pro file and setup the build path.

For [Plugins](Plugins "wikilink") aggregated plugins project it will be:

    C:\projects\sqlitestudio\output\build\Plugins

For any external plugin that you want to compile (that is outside of [Plugins](Plugins "wikilink") project), it will be similar:

    C:\projects\sqlitestudio\output\build\YourPluginName

and so on...

### Qt dependencies

To run compiled binaries you can either:

1. Add `C:\projects\sqlitestudio\output\SQLiteStudio` to `PATH` environment variable (and restart QtCreator if it was already running).
2. Alternatively you can copy all dependency dll files into the sime directory where SQLiteStudio.exe will be created, that is to: `C:\projects\sqlitestudio\output\SQLiteStudio`. Files to be copied include:

    - All `*.dll` files from `C:\projects\lib` (this directory and its contents were described in [Compiling application from sources](Compiling_application_from_sources "wikilink"))
    - Another set of files will be copied from your Qt installation directory (`C:\Qt\x.x.x\mingwxx_32\bin`). Files will be: `Qt5Core.dll Qt5Cored.dll Qt5Guid.dll Qt5Gui.dll Qt5Networkd.dll Qt5Network.dll Qt5PrintSupportd.dll Qt5PrintSupport.dll Qt5Scriptd.dll Qt5Script.dll Qt5Svgd.dll Qt5Svg.dll Qt5Widgetsd.dll Qt5Widgets.dll Qt5Xmld.dll Qt5Xml.dll libgcc_s_dw2-1.dll libstdc++-6.dll libwinpthread-1.dll`
    - Last set of files to be copied are Qt plugins. Thei are in `C:\Qt\x.x.x\mingwxx_32\plugins`.
        * Copy entire directory `C:\Qt\x.x.x\mingwxx_32\plugins\iconengines` to `C:\projects\sqlitestudio\output\SQLiteStudio\iconengines`
        * Then do the same for remaining plugin directories: `imageformats`, `platforms`, `printsupport` and `styles` (the last one is for more recent Qt versions, it was absent in older).

### That's it!

Output executables and plugins will be placed in:

    C:\projects\sqlitestudio\output\SQLiteStudio

You can compile project, then compile plugins (that's the dependency order), write some code and recompile it. n case of problems, ask on [forum](http://forum.sqlitestudio.pl/viewforum.php?f=13).

### Optional steps

#### Multiple CPUs

If you have multiple CPU cores, you might want to use them for faster compilation. In QtCreator, in "Projects" mode there is a "make" step for build. Expand this step for details and add command line argument for it:

    -j 4

The number reflects number of CPU cores that will be used.

#### Unit tests

[Unit tests](http://en.wikipedia.org/wiki/Unit_testing) are disabled by default. If you want to enable that sub-project, ou need to go to "Projects" mode, find "qmake" additional arguments and add:

    "DEFINES += tests"

After QtCreator refreshes new project settings (after couple of seconds) you should see unit tests as a Run targets.
</details>