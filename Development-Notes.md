# Music Score

## VexFlow

### Layout

After some experimentation, VexFlow seems to leave all layout up to the library user. This affects drawing by requiring the manual placement of individual bars, be it horizontally or vertically. This should allow for better performance when drawing changes to the music because only those bars will need to be redrawn.

To handle bars for different staffs a row and column system is adopted. Each row contains a list of columns.
The columns contain the bars to place for each staff. This allows all the bars for each column to have the exact same width and it allows the notes to be laid out while considering the notes in the other bars. Each column is gets its width from its contents, and each column is laid beside the previous column.

### Bar Creation

To create a bar all notes are converted to a Vex.Flow.Voice. Then the Vex.Flow.Formatter is used to calculate the minimum required space for the notes. This minimum space is scaled up by some factor (currently 2), and then the notes are formatted to fit that width.

To find the width of the bar, and stave is temporarily created with the MAX_WIDTH of the bar and set on point 0,0. Then any extra width for the stave is extracted by using the stave's note starting location, ending location. ~~Then any extra width for the stave is extracted by using the stave's note starting location, ending location, and the width and padding of all Vex.Flow.StaveModifier.Position.END Vex.Flow.StaveModifier elements.~~ This allows the notes to fit perfectly into the stave purely based on the amount of space needed by the notes

### Bar Wrapping

To determine if a bar needs to be wrapped, the total width of an non-wrapping bar is calculated as mention above. If the width is too much for the current row, a new row is started. In the case of a new row, extra bar modifiers need to be added and the total width of the stave needs to be recalculated. Once complete the bar is drawn as the start to a new row.

### Row Filling

To force a row to fill the entire width, the whole row is only drawn when it is complete. To draw the full row, each bar has its percentage of the total width calculated. This percentage is then applied to the maximum width and the X position is updated from the previous bar. Finally, with all the values updated, the bar is drawn.

## JSON Format

* Each bar stores its exact notes. Allows bars to be too full, or incomplete, which is desired.
* Each bar stores its own time signature so that time signatures for bars are easily changed, and when rendering the previous bar would only need to be checked to determine if the current bar needs to show a time signature.
* Each bar stores its own key signature, for the same reason as time signatures.

```JavaScript
// Note
{
  'letter' : <string>,
  'octave' : <number>,
  'accidental', <string>
}

// Tick
{
  'duration' : <string>,
  'notes' : [ <Note>, ... ]
}

// TimeSignature
{
  'upper' : <number>,
  'lower' : <number>
}

// Bar
{
  'timeSig' : <TimeSignature>,
  'keySig' : <string>,
  'ticks' : [ <Tick>, ... ]
  'modifiers' : {
    'begin' : <string>,
    'end' : <string>
  }
}

// Staff
{
  'clef' : <string>,
  'bars' : [ <Bar>, ... ]
}
```