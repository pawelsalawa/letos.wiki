Definition
----------

| Language:            | Tcl                                                                                                                |
|----------------------|--------------------------------------------------------------------------------------------------------------------|
| Plugin for language: | [ScriptingTcl](ScriptingTcl "wikilink")                                                                            |
| How to use:          | Create [custom SQL function](User_Manual#Custom_SQL_function "wikilink"). Suggested name: tcl                      |
| Function arguments   | code                                                                                                               |
| Function usage:      | SELECT tcl('glob -nocomplain \*'); -- _lists files in current directory_<br>SELECT tcl('expr rand()'); -- _generates random number_                                                               |
| Description:         | Executes any Tcl code passed as a string in first argument to the function and returns result from that execution. |

Code
----

``` tcl
eval [lindex $argv 0]
```
