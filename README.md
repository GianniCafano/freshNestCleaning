# FreshNest

Marketing website for **FreshNest**, a premium home cleaning service based in England. Built with Astro 4 and Tailwind CSS, designed to be deployed on Netlify.

## Tech stack

- [Astro 4](https://astro.build) — static site framework
- [Tailwind CSS v3](https://tailwindcss.com) — utility classes via `@astrojs/tailwind`
- [Netlify Forms](https://docs.netlify.com/forms/setup/) — contact form with no backend required
- [Cormorant Garamond + Jost](https://fonts.google.com) — Google Fonts

## Project structure

```
src/
├── layouts/
│   └── Layout.astro        # HTML shell, fonts, meta tags
├── pages/
│   └── index.astro         # Single-page site
└── styles/
    ├── global.css           # Design tokens, CSS reset, Tailwind entry point
    ├── utils.css            # Button variants, shared utilities
    ├── nav.css
    ├── hero.css
    ├── about.css
    ├── services.css
    ├── pricing.css
    ├── contact.css
    └── footer.css
public/                      # Static assets (images, favicon)
```

## Getting started

```bash
yarn install
yarn dev
```

The dev server runs at `http://localhost:4321`.

## Build & deploy

```bash
yarn build       # outputs to dist/
yarn preview     # preview the production build locally
```

The site is configured to deploy on Netlify. Push to the main branch to trigger a deploy. The contact form is handled by Netlify Forms — no additional configuration needed once the site is live.

## Design tokens

All colours and typographic variables are defined as CSS custom properties in `src/styles/global.css`:

| Token | Value | Usage |
|---|---|---|
| `--dark` | `#2F5D5B` | Primary teal |
| `--muted` | `#4E8B6F` | Secondary teal |
| `--accent` | `#6FA38C` | Accent green |
| `--accent-light` | `#8FBF9A` | Accent hover |
| `--light` | `#F2F2F2` | Background / light text |

## Contact

Business email: maria@freshnestclean.co.uk
