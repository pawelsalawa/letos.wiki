Definition
----------

| Language:            | Qt Script                                                                                                                 |
|----------------------|---------------------------------------------------------------------------------------------------------------------------|
| Plugin for language: | [ScriptingQt](ScriptingQt "wikilink")                                                                                     |
| How to use:          | Create [custom SQL function](User_Manual#Custom_SQL_function "wikilink"). Suggested name: int2ip        |
| Function arguments   | Keep undefined                                                                                                            |
| Function usage:      | select int2ip(3232235521); |
| Description:         | Converts integer representation of IPv4 to the X.X.X.X representation. |

Code
----

**The code:**

``` javascript
return ( (arguments[0]>>>24) +'.' + (arguments[0]>>16 & 255) +'.' + (arguments[0]>>8 & 255) +'.' + (arguments[0] & 255) );
```
