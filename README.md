# Cursor website clone project

hi! this is my first big project where i tried to recreate the cursor.com landing page. i used only html and css to make it look as close as possible to the real thing. i didnt use any javascript or bootstrap because i wanted to learn the basics first.

### what i built
i built all the sections from the assignment list:
- **nav bar**: i centered the links and put the buttons on the right side using floats.
- **hero area**: has a big title and a box for the editor screenshot.
- **trusted logos**: a row of company logos like openai.
- **features**: two sections that switch sides (text on left, then text on right).
- **cards**: a grid of three boxes for extra features.
- **testimonials**: cards with quotes from developers.
- **updates**: a simple list showing the latest changelog.
- **footer**: columns with links to product and social media.

### fonts and colors used
- **font**: i used 'Inter' from google fonts because it looks very modern.
- **background**: i used `#050505` which is a very dark black color.
- **text**: i used white and gray (`#888`) so the hierarchy looks correct.
- **borders**: i used `#222` to make the lines very subtle.

### how i made it
i used a lot of `float: left` and `float: right` to move things around. since floats can be tricky, i used a class called `.clear` to fix the layout when it broke. i also used `margin-top: -25px` in the navbar to fix the alignment of the buttons which was a bit hard to get right.

### how to see the site
1. download all files in this repo.
2. make sure the images like `logo.png` and `hero-ui.png` are in the same folder.
3. open `index.html` in your chrome or safari browser.

thanks for looking at my code!
