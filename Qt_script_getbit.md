Definition
----------

| Language:            | Qt Script                                                                                                             |
|----------------------|-----------------------------------------------------------------------------------------------------------------------|
| Plugin for language: | [ScriptingQt](ScriptingQt "wikilink")                                                                                 |
| How to use:          | Create [custom SQL function](User_Manual#Custom_SQL_function "wikilink"). Suggested name: getBit                      |
| Function arguments   | bitIndex, intValue |
| Function usage:      | SELECT getBit(0, some_integer_column) |
| Description:         | It extracts bit of given index from a given integer value |

Code
----

``` javascript
return ((1 << arguments[0]) & arguments[1]) >> arguments[0]
```
