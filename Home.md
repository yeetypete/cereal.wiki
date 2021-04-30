Welcome to the cereal wiki!

# What Is Cereal?

Cereal is a lightweight serial terminal and plotter built with the Qt platform.

Demo video: https://youtu.be/ZQ4cc2fASzA

## Commands

### Serial Commands

`connect` : opens serial connection on currently selected port

`disconnect` : closes current serial connection

`baud [baudrate]` : sets baudrate to `[baudrate]`

`send [message]` : writes `[message]` to serial connection

### Charts Commands

`xrange range` : sets the range for the x-axis in units of milliseconds or samples

`yrange y_min y_max` : sets the minimum and maximum axis values.