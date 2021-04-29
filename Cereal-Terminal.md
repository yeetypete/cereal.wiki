The cereal terminal allows control of the serial monitor/plotter via a classic terminal interface. 

## Commands

`connect` or `c` : opens serial connection on currently selected port

`disconnect` or `dc` : closes current serial connection

`baud [baudrate]` : sets baudrate to `[baudrate]`

`send [message]` : writes `[message]` to serial connection

`clear` : clears terminal window

`save [filename]` : saves data in serial monitor to file `[filename]`

`xrange [range]` : sets x-axis display range to [range]

`yrange [lower] [upper]` : sets y-axis display range to [lower]:[upper]

`yrange [flags]` : set y-axis display flag to `[flag]` Flags: `auto`,`manual`,`mirror`,`nmirror`,`smooth [delay]`,`nsmooth`

`rename [signal] [name]` : renames signal [signal] to [name] 