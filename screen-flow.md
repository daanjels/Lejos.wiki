### Objective
Putting a text on the EV3 display is sometimes a hassle. When you change the text, you often have to rewrite several lines of code. Create a helper method that takes a string and flows it onto the EV3 display.  

### Requirements
Basically the method should apply a simple word wrap, no hyphenation required.
- wrap lines on spaces
- wrap lines on dashes
- wrap lines on new-line characters
Words longer than the display width should wrap to the next line.
If text is longer than the available space on the display, the overflow should be scrollable.

### Analysis
Screen parameters
- screen width: 178 pixels
- screen depth: 128 pixels
Text options
- 8 lines of 18 characters
- 3 font sizes: small, default, large
note: the idea to adapt the font size when the text is very long, is not an option as the small text is really very small. Better to make the text scrollable

### Solution
