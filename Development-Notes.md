# Music Score

## VexFlow

* After some experimentation, VexFlow seems to leave all layout up to the library user. This affects drawing by requiring the manual placement of individual bars, be it horizontally or vertically. This should allow for better performance when drawing changes to the music because only those bars will need to be redrawn.