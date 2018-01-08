## Notes and to-do list

## Preprocessing

### Bursting of pdf
- Now uses `pdftk`: make sure this works on OSX and Windows

### Conversion to jpg
- Now uses the program `convert` that is part of `imagemagick`
- The resolution of `jpg` files is set to 300 dpi. If we change this, it will impact the finding of lines (as measures are in pixels).

### Page cleaning
- Is there a way to make images sharper?
- Can we get rid of the very small grains of dust without losing content?

### Page rotation
- As far as I can tell, the code now takes a very big rectangle and rotate it. It would be better to take more of a statistical approach: find all the lines in each staff, fit a linear model to each, and average the slopes.

### Finding boxes
- No effort is made to make this smart. Need code that looks for minima between any two staffs.

### Output files
- Maybe introduce different types of bookmarks? E.g., `# A first-level bookmark`, `## A second level bookmark embedded in the preceding first-level bookmark`

## GUI


## Compilation

