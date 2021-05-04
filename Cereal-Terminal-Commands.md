The cereal terminal allows control of the serial monitor/plotter via a classic terminal interface. 

### Serial Commands

The following commands allow the user to configure the serial port and perform other general serial connectivity operations in the terminal.

`connect` : opens a serial connection on the currently selected port.

`disconnect` : closes the current serial connection.

`baud [baudrate]` : sets baudrate to `[baudrate]`.

`send [message]` : writes `[message]` to the current serial connection.

`clear` : clears the terminal window.

`save [log0.txt]` : saves the raw serial data to the textfile `log.txt`

### Chart Commands

The chart commands enable the user to customize the chart view in real-time.

`tdomain` : sets the current x-axis domain to the time domain with units of milliseconds. **NOTE:** this command is not yet supported in `cereal`.


`xdomain` : sets the current x-axis domain to the sample domain with units of samples. **NOTE:** this command is not yet supported in `cereal`.

`xrange [range]` : sets the range for the x-axis in units of milliseconds or samples. Omitting `[range]` will apply the default range of 5000 milliseconds or 100 samples depending on the x-axis domain.

`yrange [lower] [upper]` : sets y-axis display range to `[lower]:[upper]`.

`yrange manual` : sets the y-axis to manual mode. The y-axis will no longer be automatically adjusted to fit the visible serial data in the chart window.

`yrange auto` : sets the y-axis to auto mode. The y-axis will be automatically adjusted to fit the serial data using an instantaneous adjustment strategy.

`yrange smooth [multiplier]` : sets the y-axis to smooth mode with a `[multiplier]` of 1. If no multiplier is provided, the default multiplier of 1 is applied. In smoothing mode, the y-axis gradually shrinks to fit the bounds of the visible serial data.

`yrange nsmooth` : disables y-axis smoothing.

`yrange mirror` : mirrors the y-axis range about zero.

`yrange nmirror` : disables y-axis mirroring.

`rename [current_name new_name]` : renames a signal from its current name to a new name in the chart legend. The use of whitespace characters in the name is currently not supported.