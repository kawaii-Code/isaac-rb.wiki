Isacc-rb is **FREE** and **OPEN SOURCE** ruby gem for developing games running in terminal.

Isaac-rb functions and methods are listed below.

### Canvas::new(width, height)
Returns an instance of the canvas class - a canvas of size \<width> x \<height>, filled with spaces.
### Canvas.inspect()
Returns a copy of the canvas as a two-dimensional array of characters.
### Canvas.display()
Updates the terminal screen and displays the canvas.
### Canvas.draw_circle(x, y, d, color=, symbol=)
Draws a "pixelated" circle on the canvas with center at point (x, y) and diameter d. The circle cells are filled with the symbol of color color.
### Canvas.fill_circle(x, y, d, color=, symbol=)
Draws a circle as in the draw_circle method, and additionally fills it with the symbol of color color.
### Canvas.draw_rect(x, y, width, height, color=, symbol=)
Draws a <width> x <height> rectangle on the canvas with the top-left corner at point (x, y). The rectangle cells are filled with the symbol of color color.
### Canvas.fill_rect(x, y, width, height, color=, symbol=)
Draws a rectangle as in the draw_rect method, but fills it with the symbol of color color.
### Canvas.clear()
Replaces all canvas cells with spaces.
### Canvas.fill(symbol)
Replaces all canvas cells with symbol.
### Canvas.draw_text(x, y, string, color=, transparent_spaces=false)
Displays the string on the canvas character by character from left to right, starting from cell (x, y).

Separately, the newline character needs to be handled: it is not displayed, instead the subsequent characters will be displayed starting from the cell (x, y + 1).

If the transparent_spaces argument is true, then spaces do not change the value of the cell where they should be written, but simply skip it.
### Canvas.symbols[y][x] = symbol
Writes the symbol to cell (x, y). When attempting to write a multi-character string or newline, it throws an _IncorrectSymbol_ error.
### Canvas.colors[y][x] = color:string
Changes the color of the canvas cell to the color specified as a string of hexadecimal digits.

For example, to make cell (2, 3) red, you can do the following:

`canvas.colors[3][2] = "#ff0000"`
### Canvas.colors[y][x] = color:tuple
Changes the color of the canvas cell to the color specified as a tuple of three numbers.

For example, to make cell (2, 3) red, you can do the following:

`canvas.colors[3][2] = [240, 0, 0]`
### key(char)
Returns true if the char key is currently pressed and false otherwise.

For example, to check is key down has pressed you can do the following:

`key(:keydown)`
