Definition
----------

| Language:            | Qt Script                                                                                                                 |
|----------------------|---------------------------------------------------------------------------------------------------------------------------|
| Plugin for language: | [ScriptingQt](ScriptingQt "wikilink")                                                                                     |
| How to use:          | Create [custom SQL function](User_Manual#Custom_SQL_function "wikilink"), set it to "aggregate" type. Suggested name: stddev |
| Function arguments   | Keep undefined                                                                                                            |
| Function usage:      | SELECT stddev(colName) from tableName |
| Description:         | SQLite offers an "Average" function, but no "Standard Deviation" function. This is easy to build using the Function Editor as an "Aggregate Function" by the name of StdDev.                                                            
| Author:              | @JrgMyr |
|

Code
----

**Initialization code:**

``` javascript
n=0;
summe=0.0;
quadrate=0.0;
```

**Per step code:**

``` javascript
n++;
summe = summe + arguments[0];
quadrate = quadrate + (arguments[0] * arguments[0]);
```

**Final step code:**

``` javascript
return Math.sqrt(quadrate / n - (summe / n * summe / n));
```
