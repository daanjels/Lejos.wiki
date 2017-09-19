### Objective
Putting a text on the EV3 display is sometimes a hassle. When you change the text, you often have to rewrite several lines of code. So I wanted to create a helper method that takes a string and flows it onto the EV3 display.  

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

_Note:_ I considered the idea to adapt the font size when the text is very long, but didn't like this option as the small text is really very small. So I'd rather make the text scrollable

### Solution
**Chop up the string**
1. Take a string, divide it into lines (using the \n character)
2. Look for spaces or dashes, starting from the 18th character
3. Remove the space when splitting
4. Keep the dash when splitting

**Put the result on the screen**
1. Draw the result line by line
2. If the result is more than 8 lines, add a scroll-down arrow
3. Wait for the user to press the down arrow, then show the next line 

The code is [here](https://github.com/arqetype/Lejos/blob/master/EV3-project/src/myEV3/Screen.java).