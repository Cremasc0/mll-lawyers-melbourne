# MLL Lawyers & Consultants — Melbourne

Website for **MLL Lawyers & Consultants**, a boutique Melbourne law practice at Level 6,
160 Queen Street, Melbourne VIC 3000.

- **Live preview:** https://cremasc0.github.io/mll-lawyers-melbourne/

> **This deployment is a design demonstration, not a live site.** It is not operated by,
> endorsed by, or affiliated with the practice. The practice information shown is drawn
> from the practice's publicly listed website, which the banner and footer both state.
> Watermarks, a `noindex` directive, a printed specimen mark and a footer disclaimer are
> in place to make the demo nature clear. See [Demo mode](#demo-mode) for how to strip
> them out.

## Demo mode

The preview is marked in four places, each tagged `[DEMO LAYER` so `grep` finds them all:

| Where | What it does |
| --- | --- |
| `<head>` | `[DEMO]` title prefix; `noindex, nofollow, noarchive, nosnippet, noimageindex` |
| Banner | Sticky ink-coloured bar above the header. It slides out of view as you scroll down and returns when you scroll back up, with a 4px threshold so small scrolls do not flicker and it always shows within 80px of the top |
| Overlay | Fixed, tiled `DEMO / DESIGN PREVIEW` watermark at 5.5% opacity, `pointer-events: none` so the form stays fully usable |
| Footer | Disclaimer naming the demo nature and the source of the practice information |

Two further safeguards:

- **Print.** The print stylesheet isolates Form MLL-01, so a printed or PDF'd sheet is the
  most convincing "official" artifact this preview can produce. Printing therefore shows
  the banner, a `SPECIMEN ONLY — NOT A VALID MLL LAWYERS FORM` strip across the sheet, and
  the watermark.
- **Logo export.** The footer's "Download Logo (.svg)" button is hidden, so the preview
  does not hand out a vector logo.

### Copyright position

The design is retained by its author, not signed over to the practice:

> Design preview © 2026 Jenson Cremasco. The design, code and assembly of this page are
> supplied for evaluation only. They are not licensed for use, publication or
> redistribution until an engagement is agreed in writing.

The practice's name and the factual information about the practice remain the practice's
own.

### Removing demo mode for production

1. Delete every block containing `[DEMO LAYER` (four in `index.html`).
2. Delete the `<meta name="robots" ...>` tag and the `[DEMO]` prefix in `<title>`.
3. Delete the `.footer-download-wrap { display: none !important; }` rule to restore the
   logo button.
4. Replace the copyright notice, banner text and footer notice with the practice's own
   wording once the work is engaged.

## What's in this repo

The site is a single, self-contained HTML page plus the logo assets.

```
.
├── index.html               # Markup, styles and behaviour
├── assets/
│   ├── mll-logo.png         # Logo for light backgrounds (see note below)
│   ├── mll-logo-original.png# The supplied file, unmodified
│   └── mll-favicon.png      # Square icon derived from the logo
├── .nojekyll
├── .gitignore
└── README.md
```

### About the logo

The supplied logo was built for a dark background: its "LAWYERS & CONSULTANTS" text is
`#E8E8E8`, which against the site's `#F7F6F2` paper is a contrast ratio of about 1.15:1 —
effectively invisible. `mll-logo.png` is the supplied file with **only** that near-white
text remapped to the site's slate (`#526475`), leaving the gold `M` and grey `LL`
untouched. The original is kept alongside it so nothing is lost.

The source is a 262×53 PNG, so it is displayed at 208px wide to avoid upscaling. A
vector (SVG) or 2× raster version from the practice would be better for retina screens.

## Content source

Copy and facts are aligned to <http://www.mlllawyers.com.au/>, whose public pages are Home,
About, Services (with eight service pages), Contact, and Website Terms of Use / Privacy
Policy.

The eight service areas are taken directly from the live site: Business Sales and
Purchases; Business Structuring – Succession Planning; Contracts – Preparing, Advising and
Negotiating; Corporations and Commercial; Franchising and Licensing; Immigration Law;
Intellectual Property, Copyright, Trade Marks; and Property and Investing in Property.

Each is wired to a matching Form MLL-01 checklist, so the matter tabs, the filter groups,
the enquiry form's matter list, the checklist data and the form state all use the same
eight keys.

### Details not confirmed by the live site

| Detail | Position taken |
| --- | --- |
| Opening hours | The live site publishes none. The page says "By appointment" rather than inventing hours |
| "Mark L. Lovell & Associates" | Appears in the brief and the earlier draft, but **not** on the live site. Removed from the hero, footer, print letterhead and metadata; the public-facing name used is MLL Lawyers & Consultants |
| "Mark L. Lovell, Principal Solicitor" and portrait | No named principal or staff photograph appears on the live site. The attributed bio and portrait frame were removed rather than invented |
| "Liability limited by a scheme approved under Professional Standards Legislation" | Not stated on the live site, so removed. Only the general-information disclaimer is kept |
| Practice areas beyond the eight | The earlier draft listed conveyancing, retail leasing, estate planning, wills and probate, and civil disputes. None are on the live site, so all were replaced |

### Claims to confirm before the site goes live

- **MARN 1277676** is the migration agent registration number shown on the live site. It is
  reproduced on the page because registration must be displayed where immigration
  assistance is offered — but the practice should confirm it is current.
- **"Competitive pricing"** and the fee statements are summaries of the practice's own
  published wording, not quotations.
- The practice may wish to add a principal's name, admissions and a photograph, which the
  live site does not provide.

## Running locally

Open `index.html` in a browser, or serve it over HTTP:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

Hosted with **GitHub Pages** from the `main` branch, repository root. Any push to `main`
republishes the site.

## Contact

| | |
| --- | --- |
| Practice | MLL Lawyers & Consultants (mlllawyers.com.au) |
| Address | Level 6, 160 Queen Street, Melbourne VIC 3000 |
| Postal | GPO Box 4630, Melbourne VIC 3000 |
| Phone | +61 414 580 588 |
| Fax | +61 3 9376 4027 |
| Email | info@mlllawyers.com.au |
| Migration | MARN 1277676 |

## Notes

- The design, code and assembly of this page are © 2026 Jenson Cremasco and are not
  licensed for use, publication or redistribution until an engagement is agreed. See
  [Copyright position](#copyright-position).
- The page is a static front end only. The enquiry form is handled client-side; it does not
  post to a backend, so connecting it to a form endpoint is required before it can deliver
  mail.
- Photograph frames are left as labelled plates rather than filled with the practice's
  low-resolution site banners (665×273), which would not survive the mount sizes.
