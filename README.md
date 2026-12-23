# Vanessa Theme Ament - pages

Static pages (no build step). Deploy this folder as-is.

- `/`             landing page (V T A, portfolio cards)
- `/holy-foley/`  Holy Foley! digital press packet
- `/press-kit/`   Holy Foley! press kit, with `Holy_Foley_Press_Kit.pdf`

All links between pages are relative, so the site works on any domain or subdomain.

## Fonts (for all future pages)

Inter is self-hosted in `/fonts/` (no Google Fonts requests). On a new page add
`<link rel="stylesheet" href="/fonts/inter.css">` in the head and use
`font-family: Inter, "Helvetica Neue", Arial, sans-serif`. Existing pages embed it directly.
