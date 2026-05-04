# Personal Portfolio — Elegant & Luxury Theme

A refined, luxury-aesthetic personal portfolio built with pure HTML, CSS, and JavaScript.
No frameworks or dependencies — open `index.html` in any browser or use VS Code Live Server.

---

## 📁 File Structure

```
portfolio-luxury/
├── index.html           ← Main HTML (all sections)
├── css/
│   └── style.css        ← All styles, variables, responsive rules
├── js/
│   └── main.js          ← Cursor, scroll reveal, form, parallax
├── assets/              ← Add your photo & resume here
│   ├── photo.jpg        ← Your profile photo (replace placeholder)
│   └── resume.pdf       ← Your downloadable résumé
└── README.md
```

---

## 🚀 Quick Start in VS Code

1. Unzip and open the `portfolio-luxury` folder in VS Code
2. Install the **Live Server** extension (by Ritwick Dey)
3. Right-click `index.html` → **"Open with Live Server"**

---

## ✏️ How to Customize

### 1 — Your Name & Initials
In `index.html`, find and replace:
- `Your Name` → your full name (appears in nav, footer, preloader)
- `YN` → your initials (preloader)

### 2 — Your Profile Photo
1. Add your photo to `assets/photo.jpg`
2. In `index.html`, find the `.photo-placeholder` div and replace the `<svg>` with:
   ```html
   <img src="assets/photo.jpg" alt="Your Name" style="width:100%;height:100%;object-fit:cover;" />
   ```

### 3 — Your Details
Search for these placeholders and replace:
| Placeholder              | What to change to           |
|--------------------------|-----------------------------|
| `you@example.com`        | Your email                  |
| `Your City, Country`     | Your location               |
| `+1 (000) 000-0000`      | Your phone number           |
| `Creative Professional`  | Your title/role             |
| `Your University`        | Your school                 |
| `8` (years)              | Your years of experience    |

### 4 — Projects
Each `.project-item` has:
- `--c1` / `--c2` CSS variables on the element for the gradient colors
- `.pv-label` — the category label on the visual
- `.project-year`, `.project-tags-inline` — metadata
- `.project-title`, `.project-desc` — main content
- `.project-link` — update `href="#"` with real URLs

### 5 — Colors & Palette
In `css/style.css`, edit the `:root` block:
```css
--gold:        #c9a84c;   /* Main accent — change to your preferred gold/accent */
--cream:       #faf7f2;   /* Page background */
--dark-bg:     #1a1814;   /* Dark sections */
--charcoal:    #1c1a17;   /* Headings */
```

Alternative accent colors:
- Champagne:  `#d4b483`
- Rose Gold:  `#c08060`
- Silver:     `#aab0b8`
- Deep Teal:  `#4a8080`

### 6 — Fonts
Fonts are loaded via Google Fonts. Current pairing:
- **Cinzel** — Display / labels (Roman-inspired, geometric)
- **Cormorant Garamond** — Headings / body serif (elegant, high-contrast)
- **Jost** — UI / body sans (geometric, clean)

To change, update the `<link>` in the `<head>` and the CSS variables:
```css
--serif:   'Cormorant Garamond', Georgia, serif;
--display: 'Cinzel', serif;
--sans:    'Jost', sans-serif;
```

### 7 — Social Links
Find `.contact-socials` and `.mobile-menu` — update `href="#"` with real URLs.

### 8 — Contact Form (Make It Work!)
The form simulates sending. To make it real, use one of:
- **Formspree** — Add `action="https://formspree.io/f/YOUR_ID"` to the `<form>` tag
- **EmailJS** — Replace the `setTimeout` in `main.js` with EmailJS `send()` call
- **Netlify Forms** — Add `netlify` attribute to `<form>` if hosting on Netlify

---

## 🌐 Deploying Your Portfolio

| Platform         | How to deploy                                             |
|------------------|-----------------------------------------------------------|
| **Netlify**      | Drag & drop the folder at netlify.com/drop               |
| **GitHub Pages** | Push to GitHub → Settings → Pages → main branch / root  |
| **Vercel**       | `npx vercel` in the folder, or import via vercel.com     |

---

## ✨ Features

- Gold & cream luxury aesthetic with warm ivory palette
- Elegant preloader with initials
- Smooth custom cursor (ring + dot)
- Sticky navigation that refines on scroll
- Cinzel / Cormorant Garamond typography pairing
- Animated hero with ornamental corner SVGs
- Dark ribbon marquee between sections
- Alternating project layout with parallax shape effect
- Dark services section with animated underlines
- Testimonial quotes section
- Refined contact form with gold borders
- Scroll-reveal animations throughout
- Fully responsive (mobile hamburger menu)

---

## 📄 License

Free for personal use. Please do not redistribute as a template.
