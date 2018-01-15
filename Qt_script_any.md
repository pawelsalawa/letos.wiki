Definition
----------

| Language:            | Qt Script                                                                                                                 |
|----------------------|---------------------------------------------------------------------------------------------------------------------------|
| Plugin for language: | [ScriptingQt](ScriptingQt "wikilink")                                                                                     |
| How to use:          | Create [custom SQL function](User_Manual#Custom_SQL_function "wikilink"), set it to "aggregate" type. Suggested name: any |
| Function arguments   | Keep undefined                                                                                                            |
| Function usage:      | SELECT any(colName) from tableName |
| Description:         | Picks random value from set of values of an aggregated column.                                                            |

Code
----

**Initialization code:**

``` javascript
n=0;
winner={};
```

**Per step code:**

``` javascript
n++;
if (Math.random()*n >= n-1)
    winner=arguments[0];
```

**Final step code:**

``` javascript
return winner;
```
