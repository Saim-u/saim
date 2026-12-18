# Saim Saeed - Portfolio

Personal portfolio site for Saim Saeed, a software engineer in Lahore, Pakistan. The site presents an overview of his work: full-stack product engineering, applied AI/ML, real-time video infrastructure, and cloud delivery, plus a filterable list of live projects and direct contact links.

The whole site is one self-contained `index.html` file. There is no build step, no framework, and no dependency install.

## Highlights

- Single file: HTML, CSS, and JavaScript live in `index.html`.
- Light and dark themes with a manual toggle, saved in `localStorage`, and automatic OS preference detection on first visit.
- No flash of wrong theme on load.
- Fully responsive layout, tested from 320px phones up to 1440px desktops.
- Editorial "About & Impact" section with experience and project stats.
- "What I do" accordion with four areas of focus. Only one panel is open at a time.
- Live projects grid with category filters (`All`, `Full-Stack`, `AI/ML`, `Real-Time`) and an accessible result count.
- Copy Email button with a confirmation toast, plus clipboard fallbacks when the browser blocks clipboard access.
- Accessible by design: semantic landmarks, skip link, visible keyboard focus rings, ARIA live regions, and respect for `prefers-reduced-motion`.
- No analytics, no trackers, no third-party scripts.

## Tech

- HTML5
- Modern CSS (custom properties, grid, flexbox, `clamp()` fluid sizing)
- Vanilla JavaScript (ES5-compatible syntax in the page script)
- Google Fonts: Plus Jakarta Sans (the only external request)

## Project Structure

```
portfolio/
  index.html   Site markup, styles, and scripts
  README.md    This file
```

Inside `index.html`:

1. `<head>`: metadata, theme color, the Google Fonts link, and a small inline script that sets the theme before first paint.
2. `<style>`: all styles, organized by section. Theme values are defined as CSS custom properties under `:root` and overridden in `[data-theme="dark"]`.
3. `<body>`: skip link, navbar, hero, marquee, About & Impact, Focus accordion, Work grid, CTA, footer, and toast.
4. `<script>` at the end of `<body>`: theme toggle, copy email with fallbacks, accordion behavior, and the project list, rendering, and filtering.

## Sections

- **Navbar**: brand mark, section links (About, Focus, Work, Contact), and the theme toggle.
- **Hero**: name, role, short pitch, primary actions (email, GitHub, LinkedIn, copy email), and an info card with location, experience, and focus.
- **Marquee**: scrolling strip of core technologies.
- **About & Impact**: editorial panel with a short bio, based-in / experience / core-focus metadata, and three stat boxes.
- **Focus**: accordion describing four service areas.
- **Work**: filterable project cards. Each card links to the GitHub profile.
- **Contact**: call to action with email and social links.
- **Footer**: brand, navigation, and copyright.

## Run Locally

Open `index.html` in any modern browser. That is all that is needed.

If you prefer a local server:

```bash
# Python 3
python -m http.server 8000

# or Node.js
npx serve .
```

Then visit `http://localhost:8000`.

## Deploy

Because the site is a static single file, any static host works:

- **GitHub Pages**: push the repository, then enable Pages for the branch root in repository settings.
- **Netlify / Vercel / Cloudflare Pages**: connect the repository, leave the build command empty, and set the publish directory to the project root.

No environment variables or build settings are required.

## Editing Content

- **Theme colors**: edit the custom properties in `:root` and `[data-theme="dark"]` at the top of the `<style>` block.
- **Accent colors**: the amber and flame accents are defined as `--amber` and `--color-flame`.
- **Projects**: edit the `projects` array in the bottom `<script>`. Each item has `title`, `cats`, `desc`, and `tags`. Cards are rendered into `#projects` on load, so no HTML changes are needed.
- **Hero and About copy**: edit the text directly in the relevant `<section>`.
- **Contact links**: update the email address in the `copy-email` handler and the `mailto:` links, plus the GitHub and LinkedIn URLs in the hero, contact, and footer areas.
- **Experience stats**: the hero card and the About stat boxes store the experience figure in text. Update both if the number changes.

## Accessibility Notes

- A skip link is the first focusable element.
- Focus rings are visible on all interactive elements.
- The theme toggle exposes its state with `aria-pressed` and an updated label.
- The toast and project count use `role="status"` and `aria-live="polite"`.
- Motion (marquee, spinning stamp, smooth scroll) is disabled under `prefers-reduced-motion: reduce`.
- Decorative elements (stars, brand mark, icons) are hidden from assistive technology.

## Contact

- Email: saeedsaim299@gmail.com
- GitHub: https://github.com/Saim-u
- LinkedIn: https://linkedin.com/in/saim-saeed-719a6a3a9

## License

Personal project. Content and design belong to Saim Saeed. You may reuse the structure and code as a reference, but do not republish the site as your own.
