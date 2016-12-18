# Music Score

## VexFlow

* After some experimentation, VexFlow seems to leave all layout up to the library user. This affects drawing by requiring the manual placement of individual bars, be it horizontally or vertically. This should allow for better performance when drawing changes to the music because only those bars will need to be redrawn.

## JSON Format

* Bars are not calculated automatically, so each bars stores its exact notes.
* Each bar stores its own time signature so that time signatures for bars are easily changed, and when rendering the previous bar would only need to be checked to determine if the current bar needs to show a time signature.

```JavaScript
// Note
{ 'letter' : <string>, 'octave' : <number> }

// Tick
{ 'duration' : <string>, 'notes' : [ <Note>, ... ] }

// TimeSignature
{ 'upper' : <number>, 'lower' : <number> }

// Bar
{ 'time' : <TimeSignature>, 'ticks' : [ <Tick>, ... ] }
```