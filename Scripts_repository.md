Custom SQL function scripts
---------------------------

See [Custom SQL functions chapter in User Manual](User_Manual#custom-sql-functions "wikilink") for instructions how to use Custom SQL function scripts.

### JS scripts

-   [`cnt()`](Qt_script_count "wikilink") - replicates standard count(\*) function from SQL - it's a simple example of how to implement aggregate function
-   [`any()`](Qt_script_any "wikilink") - it will select randomly one value from entire set of aggregated values of the passed column
-   [`stddev()`](Qt_script_stddev "wikilink") - "Standard Deviation" function
-   [`frmInt()`](Qt_script_frmint "wikilink") - Formats integer numbers with separators every three digits
-   [`frmAmt()`](Qt_script_frmamt "wikilink") - Formats decimal numbers with separators every three digits and comma with two digits following at the end.
-   [`ip2int()`](Qt_script_ip2int "wikilink") - Converts IPv4 to integer
-   [`int2ip()`](Qt_script_int2ip "wikilink") - Converts integer to IPv4
-   [`displayContext()`](Display_execution_context "wikilink") - if you're not sure what variables do you have available in your QtScript function, check it with this function
-   [`getBit()`](Qt_script_getbit "wikilink") - extract bit from integer

### Tcl scripts

-   [`find()`](Tcl_script_find "wikilink") - finds occurrence of given string in all tables in the database
-   [`saveToFile()`](Tcl_script_saveToFile "wikilink") - creates a file for each data row
-   [`tcl()`](Tcl_script_eval "wikilink") - runs any Tcl code passed in first argument to the function
-   [`resequence()`](Tcl_script_reindex "wikilink") - regenerates IDs in table's column, so it does not have gaps. Handles foreign tables too.
-   [`isLatin1()`](Tcl_script_is_latin_1 "wikilink") - checks if passed string contains only a Latin-1 characters
-   [`map_pg_tables()`](Tcl_script_map_pg_tables "wikilink") - register all tables of given PostgreSQL database as corresponding local `VIRTUAL TABLE` (requires [VirtualPG](https://www.gaia-gis.it/fossil/virtualpg/index) SQLite extension)

Custom collation scripts
------------------------
