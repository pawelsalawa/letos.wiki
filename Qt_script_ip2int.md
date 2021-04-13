Definition
----------

| Language:            | Qt Script                                                                                                                 |
|----------------------|---------------------------------------------------------------------------------------------------------------------------|
| Plugin for language: | [ScriptingQt](ScriptingQt "wikilink")                                                                                     |
| How to use:          | Create [custom SQL function](User_Manual#Custom_SQL_function "wikilink"). Suggested name: ip2int        |
| Function arguments   | Keep undefined                                                                                                            |
| Function usage:      | select ip2int('192.168.0.1'); |
| Description:         | Converts X.X.X.X representation of IPv4 to the integer representation. |

Code
----

**The code:**

``` javascript
return arguments[0].split('.').reduce(function(ipInt, octet) { return (ipInt<<8) + parseInt(octet, 10)}, 0) >>> 0;
```
