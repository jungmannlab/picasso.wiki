This page is dedicated to the render functions.

# File
## Open [Ctrl+O]
Open an *.hdf5 file to open in render.
## Save localizations [Ctrl+S]
Save the localizations that are currently loaded in render to an *.hdf5 file.
## Save picked localizations [Ctrl+Shift+S]
Save the localizations that are within a picked region (yellow circle). Each pick will get a different group number.
## Save pick properties
## Save pick regions
## Load pick regions
# View
# Tools 
# Postprocess

## Apply expressions to localizations.
This tool allows you to apply expressions to localizations.
### Examples: 
* `x +=1` will shift all localization by one to the right
* `x +=1;y+=1`will shift all localization by one to the right and one up
### Notes: 
* Using two variables in one statement is not supported (e.g. `x = y`)
* To filter localizations use picasso filter
### Additional commands:
* `flip x z` will exchange the x axis with y axis if z localizations are present (side projection), similar for `flip y z`
* `spiral r n` will plot each localization over the time of the movie in a spiral with radius r and n number of turns (e.g. to detect repetitive binding), `uspiral` to reverse