## Line
The Line object represents a 'line series' in Lightweight Charts and can be used to create indicators.

### set
~ Sets the data for the line.

This should be given as a DataFrame, with the columns: `time | price`

### update
~ Updates the data for the line.

This should be given as a Series object, with labels akin to the `line.set()` function.