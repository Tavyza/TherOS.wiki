Conlib, or Config library (stored in /lib/conlib.lua) is the TherOS configuration library.

`config.general(): background color, text color, unselected item color, selected item color, file manager directory color, file manager file color, "apps" directory, terminal, editor` -> General TherOS configuration.

`config.version(): system version, installer version, file manager version, centertext library version, config version, TherOS library version, terminal version` -> Contains versions of certain programs

Note: config.version will be retired in 1.1.4-B, in favor of a new config file.
The Conlib will be retired in 1.2, in favor of a new more general library for reading .tc files.

This library was added in version 1.1.2-B