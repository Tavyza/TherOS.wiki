TherOS Config Read (stored at /usr/lib/tc-read.lua, can be installed with tocr -i tc-read) is a replacement for the Conlib library that is more general use.

`tc-read.getvalue(<filepath>, <variable>): value (string)`
* `<filepath>` is a path to the .tc file to search
* `<variable>` is the variable to check the value of

`tc-read.bulk(<filepath>): data (table)`

Added in 1.2.1-B