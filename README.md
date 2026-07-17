# Deopher T. Quimbo — Portfolio

A modern, animated, fully responsive personal portfolio built with plain HTML5, CSS3, and vanilla JavaScript — no frameworks, no build tools. Designed to be deployed directly on GitHub Pages.

**Live demo:** `https://yourusername.github.io/deopher-portfolio/` (update after deployment)

---

## Overview

This site presents Deopher's background as a BS Information Systems student at Davao del Norte State College: about, academic timeline, skills, work experience, featured projects, resume download, and a contact section — wrapped in a dark, tech-inspired visual identity with a subtle animated network background, scroll reveals, a typing effect, and an accessible light/dark toggle.

## Folder Structure

```
portfolio/
│
├── index.html
├── css/
│   ├── style.css         → design tokens, layout, components
│   ├── animations.css    → keyframes + scroll-reveal utility classes
│   └── responsive.css    → mobile-first breakpoints
│
├── js/
│   ├── main.js            → navbar, theme toggle, menu, filters, form, back-to-top
│   ├── animation.js        → network canvas, cursor glow, counters, scroll reveal
│   └── typing.js           → hero typing effect
│
├── assets/
│   ├── images/            → project thumbnails / profile photo (add your own)
│   ├── icons/              → optional icon assets
│   ├── logo/                → optional logo assets
│   └── favicon/             → favicon.png
│
├── robots.txt
├── sitemap.xml
├── README.md
└── .gitignore
```

## Getting Started (local preview)

No build step is required. Either:

1. Open `index.html` directly in a browser, **or**
2. Serve it locally for a more accurate preview:
   ```bash
   npx serve .
   # or
   python3 -m http.server 8080
   ```
   then visit `http://localhost:8080`.

## Customization

- **Colors & fonts** — edit the CSS custom properties at the top of `css/style.css` (`:root` block: `--bg`, `--card`, `--accent`, `--secondary`, `--text`, font variables).
- **Content** — all copy lives directly in `index.html`; update text, links, and section content there.
- **Profile photo** — replace the placeholder circle in the hero (`.profile-placeholder`) with an `<img>` pointing to a photo in `assets/images/`.
- **Resume/CV** — add your PDF at `assets/Deopher_Quimbo_CV.pdf` (referenced by the "Download CV" buttons).
- **Projects** — duplicate a `.project-card` block in the Projects section; set `data-category` to `systems`, `web`, or `tools` so it works with the filter buttons.
- **Typing phrases** — edit the `phrases` array in `js/typing.js`.
- **Social links** — update the `href="#"` placeholders in the contact and footer sections with real GitHub/LinkedIn/Facebook URLs.
- **Contact form** — currently frontend-only (no backend). To make it functional, wire the `contactForm` submit handler in `js/main.js` to a service like Formspree, EmailJS, or your own API endpoint.

## GitHub Pages Deployment

1. Create a GitHub repository, e.g. `deopher-portfolio`.
2. Push all files, preserving the folder structure above.
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment**, set:
   - **Source:** Deploy from a branch
   - **Branch:** `main`
   - **Folder:** `/ (root)`
5. Save. The site will publish at:
   ```
   https://yourusername.github.io/deopher-portfolio/
   ```
6. Update `<link rel="canonical">`, Open Graph `og:url`, `robots.txt`, and `sitemap.xml` with the final URL.

## Accessibility & Performance Notes

- Semantic landmarks (`header`, `main`, `footer`, `nav`), skip link, and visible focus states.
- Respects `prefers-reduced-motion` — animations are disabled/minimized for users who request it.
- Sufficient color contrast on both dark and light themes.
- No external JS frameworks or heavy assets; canvas animation scales node count to viewport size.

## Credits

- Fonts: [Poppins](https://fonts.google.com/specimen/Poppins), [Inter](https://fonts.google.com/specimen/Inter), [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk), [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) via Google Fonts.
- Built for Deopher T. Quimbo, BS Information Systems, Davao del Norte State College.

## License

This project is free to use and modify for personal portfolio purposes.
