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
- Maybe it's worth taking an open source drawing program and modify it?
- It should support raster and vector graphics, and have tools like draw a box, resize a box, and remove a box.

### Standalone GUIs
If we want to start from scratch, look [here](https://docs.python.org/2/library/othergui.html)

### Browser-based
There are a number of projects with this idea. I expect the trouble to be capturing clicks from the user. But maybe we can do without? This type of things should be easy to work with. [Here](https://github.com/speezepearson/browsergui) a good example and a list of alternatives.

## Compilation
- The code can be made more general, by specifying from the command line the size of the page, the number of lines per page, and the step. 
- The code relies on `pdftk`, which I believe uses `pdflatex` to create pdfs. Maybe choose a lower impact alternative?
- The compilation is quite slow (about 1 min for the finished product)
- Need to implement: bookmarks.
- Need to implement: combine short boxes in the same line.
- https://www.daniweb.com/programming/software-development/threads/83718/paste-a-image-into-another

## On-the-fly modification
- Need to write a simple GUI to do this.

## Notes on meeting with Graham

- Can we have coordinates for bookmarks
- Can we add text or comments to the pages / images?
- Server vs. local computer
