# Lab 3 - Modern Responsive Portfolio Website

## Lab Title and Description

This lab upgrades a personal portfolio website with modern CSS. The site uses Flexbox and Grid for layout, CSS animations for the hero text and fade-in effects, hover effects and transitions on buttons, links, and project cards, and media queries so the layout adapts to desktop, tablet, and mobile screens.

The page is organized into these sections: Header, Hero, About, Skills, Projects, Contact, and Footer.

## Files

- `index.html` - page structure and content
- `style.css` - styling, layout, animations, and responsive rules
- `README.md` - this file

## How to View the Responsive Behavior

1. Open `index.html` in a browser (double-click the file or right-click and choose Open with a browser).
2. Press `F12` (or `Ctrl+Shift+M` on Windows, `Cmd+Option+M` on Mac) to open Developer Tools and toggle the device toolbar.
3. Select a device preset, or drag the window edge to resize it, and check the breakpoints below.

### Breakpoints Tested

| Breakpoint | Screen Size | Behavior |
|---|---|---|
| Desktop (default) | Wider than 900px | Hero shows text and image side by side. Skill and project cards use a multi-column grid. |
| Tablet | 900px and below | Hero text and image stack vertically. Grid adapts to the available width. |
| Mobile | 600px and below | Header and navigation stack. Hero text sits above the image. Grid becomes a single column. |
| Small phone | 380px and below | Avatar and buttons shrink to fit the screen width. |

## Techniques Used

- **Flexbox:** header, navigation, hero layout, and buttons
- **CSS Grid:** skills and projects using `repeat(auto-fit, minmax(...))`
- **Relative units:** `rem`, `%`, `vw`, and `clamp()` for scalable text and spacing
- **Animations:** color-shifting hero title, fade-in on load, and avatar hover effects
- **Transitions:** button, card, and navigation hover effects
- **Media queries:** breakpoints at 900px, 600px, and 380px
- **Accessibility:** animations are disabled when the user prefers reduced motion

## Author

Khushi - BCA (AI and Data Science), K.R. Mangalam University
