Writting new plugins
--------------------

The easiest way to create your own plugin is to pick up a simplest existing plugin, that is similar to one you want to create, copy it and modify. For example to create new export plugin, it's probably the best to get [CsvExport](CsvExport "wikilink") plugin. For import plugin, the [CsvImport](CsvImport "wikilink"), and so on, and so on...

### Essentials for every plugin

-   Every plugin is a separate Qt project of shared library.
-   Every plugin can be either integrated into `Plugins` project (official set of plugins) as a subproject, or it can be a independent project. The former one is easier to set up.
-   Plugin's `*.pro` file has to include `plugins.pri` from SQLiteStudio3 source code directory. If The plugin is set up as `Plugins` subproject, the line in plugin's `pro` file will look like: `include($$PWD/../../SQLiteStudio3/plugins.pri)`
-   Every plugin requires the plugin class to inherit from specific SQLiteStudio plugin class (see tutorials for specific plugin types to learn which class to inherit)
-   Every plugin requires the `SQLITESTUDIO_PLUGIN("mypluginname.json")` macro, just after the `Q_OBJECT` macro in the plugin's class
-   Every plugin requires the `mypluginname.json` [JSON file (click to learn what to put in that file)](Plugin's_json_file "wikilink") in the plugins directory, as it is referrenced by above macro.
-   If plugin provides icons or UI form files, they should be included in [Qt resources file](http://qt-project.org/doc/qt-5/resources.html) - just add a `mypluginname.qrc` file in plugin's project and add UI forms and/or icon files to that resource file.
    -   UI form files should be added with `/forms` resource prefix, so they are available to [FormManager](FormManager "wikilink")
    -   Icons should be added with any prefix, it's up to plugin implementation to provide that prefix and file name later for SQLiteStudio (certain plugin types have special method to implement for that)
    -   Every plugin that provides any resources in `qrc` file needs to call `Q_INIT_RESOURCE(mypluginname)` macro in the `Plugin::init()` method implementation and `Q_CLEANUP_RESOURCE(mypluginname)` in the `Plugin::deinit()` method implementation.

Tutorials by categories
-----------------------

Each subpage from the list below starts with the name of the official plugin that is the best candidate to be copied and modified.

-   [GeneralPurposePlugin](GeneralPurposePlugin "wikilink") - writting general purpose plugin
-   [DbPlugin](DbPlugin "wikilink") - writting database plugin
-   [ExportPlugin](ExportPlugin "wikilink") - writting export plugin
-   [ImportPlugin](ImportPlugin "wikilink") - writting import plugin
-   [PopulatePlugin](PopulatePlugin "wikilink") - writting populating plugin
-   [MultiEditorWidgetPlugin](MultiEditorWidgetPlugin "wikilink") - writting editor plugin (for editors in Form View, or Value Editor Dialog)
-   [SqlFormatterPlugin](SqlFormatterPlugin "wikilink") - writting SQL code formatter plugin
-   [ScriptingPlugin](ScriptingPlugin "wikilink") - writting scripting language plugin
-   [SyntaxHighlighterPlugin](SyntaxHighlighterPlugin "wikilink") - writting syntax highlighting plugin
-   [CustomConfigWidgetPlugin](CustomConfigWidgetPlugin "wikilink") - writting custom config widget plugin

Additional aspects of plugins development
-----------------------------------------

-   [Plugin's json file](Plugin's_json_file "wikilink")
-   [Writting plugin dependent on other plugin](Writting_plugin_dependent_on_other_plugin "wikilink")
-   [New plugin from scratch](New_plugin_from_scratch "wikilink") - if you want to create a plugin the way it was done with most official plugins, not by copying ready solutions, read this one.
-   [Plugin UI forms](Plugin_UI_forms "wikilink") - if you want your plugin to work in [Console](Console "wikilink"), but also be configurable in the [GUI client](GUI_client "wikilink")
-   [GenericPlugin](GenericPlugin "wikilink") - a base implementation of the [Plugin](Plugin "wikilink") interface for external plugins
-   [BuiltInPlugin](BuiltInPlugin "wikilink") - a base implementation of the [Plugin](Plugin "wikilink") interface for built-in (compiled-in) plugins
-   [Writting new plugin types](Writting_new_plugin_types "wikilink")
