**Figma Clone — Project Overview**

Brief
- Minimal static prototype that reproduces a Figma hero + content layout. The project contains a 5-slide hero carousel with desktop and mobile frames. The visual appearance and JavaScript behavior were preserved while moving styles and scripts to separate files.

Folder / File structure

- `/` — project root
	- `index.html` — main HTML page (loads `style.css` and `script.js`).
	- `style.css` — extracted stylesheet (all original styles moved here).
	- `script.js` — extracted JavaScript (slider logic, controls, pagination).
	- `README.md` — this file.

Quick start

1. Open the file `index.html` in any modern browser (double-click it).
2. Or serve the folder using a simple static server (recommended for consistent behaviour):

```bash
cd /path/to/assessment
python3 -m http.server 8000
# then open http://localhost:8000 in your browser
```

Notes for maintainers
- Appearance and functionality: No behavioral or visual changes were introduced — only file splitting.
- Slider settings: `slideCount` lives in `script.js` — change to add/remove slides.
- Styling: Update `style.css` to tweak layout, spacing, responsive breakpoints.
- Accessibility: Controls include `aria-label` attributes; further improvements (keyboard focus states, screen reader announcements) can be added.

Troubleshooting
- If styles or JS appear missing, confirm that `index.html`, `style.css`, and `script.js` remain in the same directory and that the browser is loading them (open DevTools → Network/Console).

Potential next steps
- Add touch-swipe support for mobile (JS).
- Add optional autoplay with pause-on-hover.
- Improve ARIA live region updates when slide changes.

If you'd like, I can add a tiny `package.json` and an npm script to run a static server, or enable touch-swipe and autoplay next. Tell me which you prefer.

---

Plain-language README (for non-developers)

What this is
- A small, local web page that shows a big “hero” area that you can slide left and right through five different pages. There are two versions: a large desktop view and a smaller phone-style view.

How to open it (the easiest way)
1. Find the `index.html` file in this folder.
2. Double-click `index.html` to open it in your web browser (Chrome, Firefox, Edge, Safari).

How to open it (if double-click doesn't work)
1. Open a command prompt or terminal.
2. Change directory to this folder, then run:

```bash
python3 -m http.server 8000
# Open http://localhost:8000 in your browser
```

What each file is (simple)
- `index.html` — the page you open in the browser.
- `style.css` — all the look-and-feel (colors, sizes, spacing).
- `script.js` — makes the slider work when you click arrows or dots.

If something doesn't look right
- Make sure all three files (`index.html`, `style.css`, `script.js`) are in the same folder.
- Open your browser's developer console (usually F12) and check for errors under the Console or Network tabs — I can help read them.

If you want changes but don't code
- Tell me what you'd like: different text, colors, larger buttons, autoplay, or swipe support for phones — I can change it and keep everything working.

Would you like me to add one-click preview (a simple dev server) or add swipe support next? Reply with which one you prefer.
