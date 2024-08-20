TherOS (stored in /lib/theros.lua) is a general library for TherOS.

`theros.run(string: path): result, error`
-> runs the specified program. does not support options or arguments yet. Returns true if the program runs successfully, and returns an error if it doesn't.

`theros.dwindow(x, y, width, height, header text): x, y, width, height`
-> Draws a border with a header in the specified area.

`theros.clamp(value, min, max): value`
-> Clamps a number between a minimum and a maximum value.

`theros.popup(header, type, text)`
-> Creates a popup in the center of the screen. valid types are: `err`, `input` (returns the inputted value), and `stdout`.

This library was added in version 1.1.3-B.