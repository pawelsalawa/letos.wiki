Definition
----------

| Language:            | Qt Script                                                                                                                 |
|----------------------|---------------------------------------------------------------------------------------------------------------------------|
| Plugin for language: | [ScriptingQt](ScriptingQt "wikilink")                                                                                     |
| How to use:          | Create [custom SQL function](User_Manual#Custom_SQL_function "wikilink"), set it to "aggregate" type. Suggested name: cnt |
| Function arguments   | Keep undefined                                                                                                            |
| Function usage:      | ``` sql
                        SELECT cnt(*) from tableName
                        ```                                                                                                                        |
| Description:         | Works just like classical count(\*) from SQL.                                                                             |

Code
----

**Initialization code:**

``` javascript
n=0;
```

**Per step code:**

``` javascript
n++;
```

**Final step code:**

``` javascript
return n;
```
