# AI / Agent Instructions

## Project Overview
**OtterDays.dev** - Ryan's personal developer portfolio website.
A static HTML/CSS/JS site designed for GitHub Pages hosting.

## Owner
- **Name:** Ryan
- **Alias:** OtterDays
- **Brand meaning:** Versatile. Smart. Calculated. Manifesting awesome days. 🦦

## Ground Rules
- Keep it simple (KISS principle)
- Don't over-engineer — this is a static portfolio, not a SaaS app
- Prefer vanilla JS over frameworks
- Maintain existing design aesthetic (glassmorphism, dark mode default)
- All features should work without a build step

## Tech Stack
- **Core:** HTML5, CSS3, Vanilla JavaScript
- **Fonts:** Google Fonts (Inter, JetBrains Mono)
- **Hosting:** GitHub Pages (static only)
- **No frameworks required**

## File Structure
```
/
├── index.html      # Main page structure
├── styles.css      # All styling (design tokens, components, responsive)
├── script.js       # Dynamic content, interactions, animations
├── README.md       # Project documentation
└── AGENTS.md       # This file
```

## Code Style
- Use CSS custom properties (variables) for theming
- JavaScript: Modern ES6+ syntax, no jQuery
- Prefer `const` and `let` over `var`
- Use meaningful variable/function names
- Comment complex logic, but let simple code speak for itself

## Design Tokens (in :root)
- `--accent-1`, `--accent-2`, `--accent-3` — Primary colors
- `--bg-primary`, `--bg-secondary` — Background colors
- `--text-primary`, `--text-secondary`, `--text-muted` — Text colors
- `--glass-bg`, `--glass-border` — Glassmorphism effects

## Current Features
- ✅ Light/Dark theme toggle with localStorage persistence
- ✅ Live US Eastern time clock in footer
- ✅ Animated hero section with code window
- ✅ Projects grid (dynamic from JS)
- ✅ Skills display
- ✅ Alias timeline showing Ryan's online identity evolution
- ✅ Responsive design

## Things to Avoid
- Adding npm/build dependencies
- Breaking the static hosting compatibility
- Over-complicating for a portfolio site
- Changing the glassmorphism aesthetic without explicit request
- Removing existing functionality without asking

## Safe Assumptions
- Modern browser support only (no IE11)
- JavaScript enabled
- No server-side rendering needed
- GitHub Pages deployment (static files only)

## When Adding Features
1. Keep changes minimal and focused
2. Update relevant CSS variables if adding new colors
3. Maintain responsive design (test at 968px and 640px breakpoints)
4. Test both light and dark themes
