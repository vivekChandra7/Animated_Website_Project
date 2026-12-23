# Sidcup Family Golf — Animated Landing Page

A responsive, animation-driven landing page for a fictional multipurpose golf facility. The project showcases scroll-based animations, a custom interactive cursor, and a modern single-page layout built with vanilla web technologies and the GSAP animation library.

This is a front-end learning and portfolio project. It is static (no backend, database, or server-side logic).

---

## Overview

The page recreates a polished marketing site experience with:

- A full-screen looping hero video and headline section
- A custom animated cursor that reacts to navigation hover states
- An infinite horizontal marquee of service categories
- Scroll-triggered reveal animations for content sections and cards
- A testimonial section with animated quotation marks
- A gallery and footer with contact details

---

## Tech Stack

| Layer        | Technology                                  |
|--------------|---------------------------------------------|
| Markup       | HTML5                                        |
| Styling      | CSS3 (custom properties, flexbox, grid)      |
| Interactivity| Vanilla JavaScript (ES5/ES6)                 |
| Animations   | GSAP 3.12 + ScrollTrigger                    |
| Icons        | Remix Icon                                   |
| Typography   | Montserrat (bundled locally)                 |

External libraries (GSAP, ScrollTrigger, Remix Icon) are loaded via public CDNs.

---

## Project Structure

```
Animated website/
├── README.md
└── sidcup-family-golf/
    ├── index.html          # Page markup and section layout
    ├── style.css           # All styles, layout, and visual design
    ├── script.js           # Cursor logic and GSAP scroll animations
    └── Assests/            # Media and font assets
        ├── hero.mp4        # Background hero video
        ├── card1.avif      # Service card imagery
        ├── card2.webp
        ├── card3.avif
        ├── page2-left.avif
        ├── page2-right.avif
        ├── favicon-32x32.png
        └── Montserrat/     # Montserrat font family (TTF) + license
```

> Note: the `Assests` folder name is kept as-is to match the existing codebase.

---

## Getting Started

No build step or package installation is required.

### Option 1 — Open directly

Open `sidcup-family-golf/index.html` in any modern web browser.

### Option 2 — Run a local server (recommended)

A local server ensures media and relative paths load reliably.

Using Python:

```bash
cd sidcup-family-golf
python -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.

Using Node (with a static server such as `serve`):

```bash
cd sidcup-family-golf
npx serve
```

---

## How It Works

- **Custom cursor** — Two elements (`#cursor` and `#cursor-blur`) follow the mouse position via a `mousemove` listener. Hovering navigation items scales and restyles the cursor.
- **Scroll animations** — GSAP's ScrollTrigger drives section color transitions, staggered card reveals, fade-ups, and parallax-style movement of the testimonial marks as the user scrolls.
- **Responsive layout** — CSS handles the multi-section structure, the looping marquee, and adaptive sizing across screen widths.

---

## Customization

- Replace media files in `Assests/` to change the hero video, cards, or imagery.
- Edit section content and copy directly in `index.html`.
- Adjust colors, spacing, and layout in `style.css`.
- Tune animation timings, triggers, and easing in `script.js`.

---

## Browser Support

Works in current versions of Chrome, Firefox, Edge, and Safari. The hero video uses `autoplay`, `muted`, and `playsinline` for broad mobile compatibility.

---

## Credits

- Animations powered by [GSAP](https://gsap.com/)
- Icons by [Remix Icon](https://remixicon.com/)
- Font: [Montserrat](https://fonts.google.com/specimen/Montserrat) (SIL Open Font License)

Design and content are for educational and demonstration purposes only.

---

## License

This project is intended for learning and portfolio use. Bundled third-party assets (fonts, libraries) retain their respective licenses.
