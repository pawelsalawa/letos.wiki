Table of Contents
=================

   * [General purpose plugins](#general-purpose-plugins)
   * [Database plugins](#database-plugins)
      * [SQLite3 (built-in)](#dbsqlite3-built-in)
      * [SQLite3MultipleCiphers](#dbsqlite3mc)
      * ~~[DbSqlite2](#dbsqlite2)~~
      * ~~[DbSqliteCipher](#dbsqlitecipher)~~
      * ~~[DbSqliteWx](#dbsqlitewx)~~
      * ~~[DbSqliteSystemData](#dbsqlitesystemdata)~~
      * [DbAndroid](#dbandroid)
   * [SQL formatter plugins](#sql-formatter-plugins)
      * [SimpleFormatter](#simpleformatter)
   * [Scripting languages plugins](#scripting-languages-plugins)
      * [QtScript (built-in)](#qtscript-built-in) (aka JavaScript)
      * [SQL (built-in)](#sql-built-in)
      * [Tcl](#tcl)
      * [Python](#python)
   * [Exporting plugins](#exporting-plugins)
      * [SQL](#sql)
      * [CSV](#csv)
      * [PDF](#pdf)
      * [HTML](#html)
      * [JSON](#json)
      * [XML](#xml)
   * [Importing plugins](#importing-plugins)
      * [CSV](#csv-1)
      * [RegExp](#regexp)
   * [Populating plugins](#populating-plugins)
      * [Constant (built-in)](#constant-built-in)
      * [Random (built-in)](#random-built-in)
      * [Random text (built-in)](#random-text-built-in)
      * [Sequence (built-in)](#sequence-built-in)
      * [Script (built-in)](#script-built-in)
      * [Dictionary (built-in)](#dictionary-built-in)
   * [Syntax highlighter plugins](#syntax-highlighter-plugins)
      * [SqliteHighlighter (built-in)](#sqlitehighlighter-built-in)
      * [QtScriptHighlighter (built-in)](#qtscripthighlighter-built-in) (aka JavaScript highlighter)
   * [Data editor plugins](#data-editor-plugins)
   * [Custom config widget plugins](#custom-config-widget-plugins)


General purpose plugins
=======================

Database plugins
================

Database plugins provide support for various SQLite database formats.

| Database plugin    | Custom SQL functions | Custom collations | SQLite extensions | Encryption | BLOB support |
|--------------------|----------------------|-------------------|-------------------|------------|--------------|
| DbSqlite3          | yes                  | yes               | yes               | no         | yes          |
| DbSqlite2          | no                   | no                | no                | no         | yes (\*)     |
| DbSqliteCipher     | yes                  | yes               | yes               | yes        | yes          |
| DbSqliteWx         | yes                  | yes               | yes               | yes        | yes          |
| DbSqliteSystemData | yes                  | yes               | yes               | yes        | yes          |
| DbAndroid          | no                   | no                | no                | no         | yes          |

-   (\*) - BLOB support in SQLite 2 is limited, see [possible issues](User_Manual#I_have_saved_binary_data_into_SQLite_2_database.2C_but_now_it.27s_damaged.2C_empty_or_truncated.21 "wikilink").

DbSqlite3 (built-in)
--------------------

This is a default plugin (that's why it's built-in) for databases. It always provides support for the most recent, official SQLite3 version.

[Binary distributions](Binary_distribution "wikilink") of SQLiteStudio also have some SQLite extensions built in (currently only [FTS](http://sqlite.org/fts3.html) in versions 1, 2, 3 and 4).

It doesn't support any encryption.

SQLiteStudio uses this plugin to store its own configuration.

DbSqlite2
---------

**DEPRECATED!** It is deprecated as of SQLiteStudio 3.3.0. For accessing SQLite 2 please use older SQLiteStudio versions.

Enables support for an old SQLite 2. It comes with SQLite 2.8.17 on board.

Compilation notes: If you're compiling this plugin by yourself, be aware that it assumes that the SQLite 2 library was compiled with UTF-8 support.

DbSqliteCipher
--------------

**DEPRECATED!** It is deprecated as of SQLiteStudio 4.0.0. SQLCipher databases are supported with [SQLite3MultipleCiphers](#sqlite3multipleciphers) plugin.

It enables support for [SQLCipher](https://www.zetetic.net/sqlcipher/) databases in SQLiteStudio.

More details [here](DbSqliteCipher "wikilink").

DbSqliteWx
----------

**DEPRECATED!** It is deprecated as of SQLiteStudio 4.0.0. This plugin was renamed to [SQLite3MultipleCiphers](#sqlite3multipleciphers).

SQLite3MultipleCiphers
----------

Bases on [SQLite3MultipleCiphers](https://github.com/utelle/SQLite3MultipleCiphers).

Enables support for multiple encrypted database formats (including wxSQLite3, System.Data.SQLite, SQLCipher databases and more).

DbSqliteSystemData
------------------
**DEPRECATED!** This plugin is deprecated as of SQLiteStudio 3.3.0. Accessing System.Data.SQLite databases is now provided by the DbSqliteWx plugin.

Enables support for System.Data.SQLite databases. This plugin is available only under Windows, because it relies on Windows API. Home page of System.Data.SQLite is https://system.data.sqlite.org/index.html/doc/trunk/www/index.wiki

DbAndroid
---------
It enables SQLiteStudio to access SQLite databases directly on the Android device. No need to pull and push database files. All queries and changes are executed directly on the device.

More details [here](DbAndroid "wikilink").

SQL formatter plugins
=====================

SQL formatter plugins are used by the SQL formater service in SQLiteStudio to format SQL statements in text input fields that are used to display SQL. That includes *SQL Editor*, *View window*, *Trigger Dialog* and many more.

These plugins can provide their own configuration options available in *Configuration Dialog*, under *Plugins* -&gt; *SQL Formatting* -&gt; *PluginName*.

SimpleFormatter
---------------

Simple formatter is more for an example (for developers) of how the formatter plugins work and how to implement them. It has very little of configuration options and doesn't provide much of a formatting. It basicly can uppercase keywords and reduce multiple whitespace characters into single one (excluding whitespaces in string values).

Scripting languages plugins
===========================

Scripting languages plugins are used in various ways across the application. Using provided scripting languages you can implement:

-   [Custom SQL functions](User_Manual#Custom_SQL_functions "wikilink"),
-   [Custom collation sequences](User_Manual#Custom_collations "wikilink"),
-   [Populating tables](User_Manual#Populating_tables "wikilink")

QtScript (built-in)
-------------------

QtScript implements ECMAScript language, which is pretty much what JavaScript is. For more details see [ScriptingQt](ScriptingQt "wikilink").

SQL (built-in)
--------------

SQL scripting plugin is a very limited one. Its main purpose was to allow writing kind of procedures (since SQLite lacks procuders), using custom SQL functions. One would implement custom SQL function with SQL scripting plugin, put various SQL statements in the implementation and then execute such "procedure" with: `SELECT` `my_procedure(arg1,` `arg2)`.

Function code that uses SQL as an implementation language can refer to input arguments using following placeholders:

-   `:argName`
-   `@argName`
-   `$argName`

For example if you implement function, that have 2 input arguments named "primary\_id" and "secondary\_id", you can write query like:

``` sql
DELETE FROM some_table WHERE pr_id = @primary_id AND sec_id = :secondary_id;
```

Using SQL scripting plugin is allowed in any other contexts, where scritping plugins are used (obviously), but SQL is not really a programming language, so it's not a good candidate for using it anywhere else.

Tcl
---

Implements [Tcl](http://www.tcl.tk) scripting language support.

For more details see [ScriptingTcl](ScriptingTcl "wikilink").

Python
------

Python plugin requires the Python 3.9 to be installed in your system.
Version 3.9 is required at least for the plugin version provided in SQLiteStudio 3.4.0. Future versions may depend on more recent Python versions and should be documented here when that happens.

At the moment no further documentation for this plugin is provided.

Exporting plugins
=================

SQL
---

Using this plugin you can make a dump of the entire database (or only some of its elements) into SQL file, which can be later executed on any database, to recreate the exactly same objects and data. You can also export results of a query, which can be later imported (executed) into other database. Files created by this plugin look more or less like this:

``` sql
CREATE TABLE table1 (id INTEGER, val TEXT);
INSERT INTO table1 (id, val) VALUES (1, 'abc');
INSERT INTO table1 (id, val) VALUES (2, 'xyz');
INSERT INTO table1 (id, val) VALUES (3, 'qwerty');
CREATE INDEX idx1 ON table1 (id);
CREATE VIEW view1 AS SELECT val FROM table1 WHERE id > 2;
```

CSV
---

PDF
---

HTML
----

JSON
----

XML
---

Importing plugins
=================

Importing plugins are usually used from Import Dialog window. However they also can be used by executing a `SELECT` query on the `import()` function, like in the example below:

``` sql
SELECT import('c:/test.csv', 'CSV', 'my_table1', 'UTF-8', 'CsvImport.Separator=1');
```

This will perform importing from the `C:/test.csv` file, using CSV plugin and the data will be put into `my_table1` table. UTF-8 will be used as charset for reading data from input file. The last argument (plugin options) depends on importing plugin used and is different, depending on the plugin chosen. Detailed description of each plugin below contains also a set of options that can be put into the last argument.

Complete list of options supported by any importing plugin can be learned by executing `SELECT` `import_options('CSV')`.

If you'd like to provide more than one option at single `import()` call, then put each option in a new line, like this:

``` sql
SELECT import('c:/test.csv', 'CSV', 'my_table1', 'UTF-8', 'CsvImport.Separator=1
CsvImport.FirstRowAsColumns=true');
```

CSV
---

Imports data from [CSV files](http://en.wikipedia.org/wiki/Comma-separated_values).

See [CsvImport](CsvImport "wikilink") for more details and usage examples.

RegExp
------

This plugin imports certain parts of text using [regular expression](http://en.wikipedia.org/wiki/Regular_expression).

See [RegExpImport](RegExpImport "wikilink") for more details and usage examples.

Populating plugins
==================

Constant (built-in)
-------------------

Random (built-in)
-----------------

Random text (built-in)
----------------------

Sequence (built-in)
-------------------

Script (built-in)
-----------------

Dictionary (built-in)
---------------------

Syntax highlighter plugins
==========================

Syntax highlighter plugins are used in any input text field that displays some code. Examples of such fields is *SQL Editor*, *Custom SQL functions* window, *Custom collations* window, etc.

SqliteHighlighter (built-in)
----------------------------

Supports SQL understood by SQLite 3 (which covers SQLite 2 as well).

QtScriptHighlighter (built-in)
------------------------------

Supports QtScript, which is more or less the same as JavaScript (aka ECMAScript).

Data editor plugins
===================

Data editor plugins provide widgets for editing specific data formats. For example it is handy to edit a numbers in a spinbox, or a date in a calendar widget. For simple types there are several editors built into SQLiteStudio. Data editor plugins can provide additional widgets to support more specialized data formats, like displaying image, highlight programming lanugage source code, etc.

Custom config widget plugins
============================

These plugins only matter to developers. Regular users won't see anything added by these plugins.

Since SQLiteStudio provides easy way for [binding configuration to widgets on UI forms](Developers_manual#Creating_configuration_container "wikilink"), some of configuration options might require unusual handling by complex widgets. Custom config widgets provide logic for how to handle those config options using widget provided on UI form. More details in [developers manual](Developers_manual "wikilink").
