# Day-19-Paths-Link-States 📁

**The Focus**
Day 18 of #30DaysOfCode was about 2 things that make a site actually navigable: 
1. How to write file paths correctly
2. How to style link states so users know what’s clickable

No frameworks. No CSS frameworks yet. Just pure HTML structure + CSS selectors for states.

**Part 1: Path Syntax - Slashes, Single Dot, Double Dot**

File paths broke my brain when I started. Today it clicked.

- **Forward Slash `/`**: Means "start from the root of the site" or "go into a folder".
  Example: `/assets/logo.png` = look from the root, then into the assets folder.
  Example: `pages/about.html` = go into the pages folder from here.

- **Single Dot `./`**: Means "start from the current folder". 
  Example: `./about.html` is the same as `about.html`. The `./` is explicit but optional. 
  I use it to remind myself: "this file is right here with me".

- **Double Dot `../`**: Means "go up one folder level". This is the big one.
  Example: You’re in `/pages/about.html` and need `index.html` from the root.
  The path is `../index.html`. 
  Need to go up 2 levels? `../../images/logo.png`

**Key takeaway**: Use relative paths for your own project files. It keeps your site portable. Move the whole folder to another computer or host, and your links still work. Save absolute URLs for external sites only.

**Part 2: Link States - Why Links Change Color**

Ever noticed links turn purple, or get underlined on hover? That’s CSS link states.

The order matters: **LoVe HAte** = `:link` `:visited` `:hover` `:active`

1. **`:link`**: A normal, unvisited link. This is the default state.
2. **`:visited`**: A link you’ve already clicked. Browsers default this to purple so users know where they’ve been.
3. **`:hover`**: When your mouse is over the link. This is for feedback. "Yes, this is clickable."
4. **`:active`**: The moment you click down on the link, before you release.

**Why they matter**: 
1. **UX**: Users need visual feedback. `:hover` says "click me". `:visited` prevents you from clicking the same article 5 times.
2. **Accessibility**: Color + underline changes help everyone understand what’s interactive.
3. **Debugging**: If your `:hover` style isn’t working, you probably wrote it in the wrong order.

**Tech Stack**
`HTML5` | `CSS Selectors` | `File Structure` | `Relative Paths`
