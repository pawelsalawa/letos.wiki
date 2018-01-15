Here you will learn how to setup development environment, how to configure projects (core application, plugins) in that environment.

Basic sourcecode setup
----------------------

First go through setup for [Compiling application from sources](Compiling_application_from_sources "wikilink").

QtCreator
---------

Then start QtCreator.

### Main application project

Let's assume that you have "SQLiteStudio3" project placed in `/home/user/projects/sqlitestudio`.

Open SQLiteStudio.pro file from the application source code (do it by right-clicking on the projects list area and selecting "**Load Project**", note that you need to have **qmake projects plugin loaded in QtCreator**). QtCreator will ask you to "configure" the project. There is only one important thing to do - define the build path (you need to expand the "Details"). Set it to the following (for both Debug and Release configurations):

    /home/user/projects/sqlitestudio/output/build

Under MacOS X you should also add 1 additional step for building, which would be a call to: `make` `bundle`. If this is not performed, the application will not be runnable from QtCreator, or from anywhere else. This step fixes library dependency paths in binaries.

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