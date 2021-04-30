Welcome to the cereal wiki!

# What Is Cereal?

Cereal is a lightweight serial terminal and plotter built with the Qt5 cross-platform application development framework.

A demo video can be found here: https://youtu.be/ZQ4cc2fASzA

## Commands

### Serial Commands

`connect` : opens a serial connection on the currently selected port.

`disconnect` : closes the current serial connection.

`baud [baudrate]` : sets baudrate to `[baudrate]`.

`send [message]` : writes `[message]` to the current serial connection.

`clear` : clears the terminal.

`save` [log.txt] : saves the raw serial data to the textfile `log.txt`

### Charts Commands

`tdomain` : sets the current x-axis domain to the time domain with units of milliseconds. **NOTE:** this command is not yet supported in `cereal`.


`xdomain` : sets the current x-axis domain to the sample domain with units of samples. **NOTE:** this command is not yet supported in `cereal`.

`xrange [range]` : sets the range for the x-axis in units of milliseconds or samples. Omitting `[range]` will apply the default range of 5000 milliseconds or 100 samples depending on the x-axis domain.

`yrange y_min y_max` : sets the minimum and maximum y-axis values.

`yrange manual` : sets the y-axis to manual mode. The y-axis will no longer be automatically adjusted to fit the visible serial data in the chart window.

`yrange auto` : sets the y-axis to auto mode. The y-axis will be automatically adjusted to fit the serial data using an instantaneous adjustment strategy.

`yrange smooth` : sets the 