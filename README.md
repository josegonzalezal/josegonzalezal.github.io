# josegonzalezal.github.io

Personal link hub and profile page for **José González Alonso** (`@josegonzalezal`), hosted via GitHub Pages and mapped to `josegonzalezal.is-a.dev`.

## Features

- **Zero dependencies**: Single self-contained `index.html` file with vanilla HTML5, CSS3, and JavaScript.
- **Adaptive theme switcher**: Three-way toggle (System, Light, Dark) with `localStorage` persistence and pre-paint bootstrap script to prevent theme flashing.
- **Data-driven configuration**: Profile metadata, social icons, and link cards are rendered dynamically via the DOM API from plain JavaScript objects (`PROFILE`, `SOCIALS`, `LINKS`).
- **Accessible & responsive**: Semantic HTML, keyboard focus indicators, `prefers-reduced-motion` support, and `<noscript>` fallback.

## Structure

```text
.
├── CNAME        # Custom domain configuration for GitHub Pages
├── index.html   # Complete markup, design tokens, theme logic, and link configuration
├── LICENSE      # MIT License
└── README.md    # Project documentation
