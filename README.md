# Task 25 - FlowApp

## What I Built
A landing page for FlowApp. It has a sticky navbar, hero section, dashboard with 3 floating cards, and a chat button.

## Positioning I Used

- **sticky**: on the navbar - stays at top when i scroll down
- **relative**: on the dashboard parent - this is important because...
- **absolute**: on the 3 floating cards - they float outside the dashboard but stay inside the relative parent
- **fixed**: on the chat button - always in bottom right corner

## My Struggle

I had a hard time understanding why absolute cards kept going to the top of the page. Then i learned that absolute needs a parent with position:relative. I added that and it worked.

## What I Learned

- sticky needs top:0 to work
- absolute without relative parent goes to page top
- fixed ignores scrolling
- z-index controls what goes on top

## Files
- index.html
- README.md

## Live Demo
https://renukanaidu365-boop.github.io/task25