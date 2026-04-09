# HOLLAFLY Cargo Express & Logistics — Static Website

Static website for **HOLLAFLY CARGO EXPRESS & LOGISTICS LTD** (RC No. 8160847), a Nigerian cargo and logistics company based at NAHCO Complex, Lagos International Airport.

---

## Pages

| Page | File | Description |
|------|------|-------------|
| Home | `index.html` | Hero banner, about summary, services overview, shipping zones, CTA |
| About | `about.html` | Company overview, business activities, trust points, registered office |
| Services | `services.html` | Detailed breakdown of all 6 services |
| Rates | `rates.html` | Full rate tables (standard + heavy), zone country reference, disclaimer |
| Contact | `contact.html` | Contact details, enquiry form, company registration details |

---

## Directory Structure

```
hollafly-site/
├── index.html
├── about.html
├── services.html
├── rates.html
├── contact.html
├── README.md
├── css2                          ← Plus Jakarta Sans @font-face declarations
├── css/
│   ├── plugins.css
│   ├── scrollbar.css
│   └── styles.css
├── js/
│   ├── jquery.min.js
│   ├── popper.min.js
│   ├── bootstrap.min.js
│   ├── core.min.js
│   ├── jquery.scrollbar.min.js
│   └── main.js
├── fonts/                        ← lg, themify, Font Awesome woff2 files
├── s/plusjakartasans/v12/        ← Plus Jakarta Sans TTF files
├── img/
│   ├── logos/                    ← HOLLAFLY brand logos & favicons
│   ├── banner/
│   ├── content/
│   ├── icons/
│   ├── bg/
│   └── services/
└── assets/
    ├── css/
    │   └── hollafly-custom.css
    └── img/                      ← additional brand images
```

---

## Asset Paths

The site is **fully self-contained** — all assets live inside `hollafly-site/` with no dependency on the parent `template/` directory.

- CSS: `css/plugins.css`, `css/scrollbar.css`, `css/styles.css`
- JS: `js/jquery.min.js`, `js/bootstrap.min.js`, `js/core.min.js`, `js/main.js`, etc.
- Images: `img/banner/`, `img/content/`, `img/icons/`, `img/bg/`, `img/services/`, `img/logos/`
- Fonts: `fonts/` (lg, themify, Font Awesome), `s/plusjakartasans/v12/` (Plus Jakarta Sans TTF)
- Custom CSS: `assets/css/hollafly-custom.css`

---

## Custom Styles

`assets/css/hollafly-custom.css` provides:
- Navbar brand text styling
- Rate table cell formatting (no-wrap, font-size)
- Card hover shadow enhancement
- Footer list span weight/opacity
- Breadcrumb link opacity
- Mobile responsive rate table hint text

---

## Company Details

| Field | Value |
|-------|-------|
| Name | HOLLAFLY CARGO EXPRESS & LOGISTICS LTD |
| RC Number | 8160847 |
| Incorporated | 7 January 2025 |
| Type | Private Company Limited by Shares |
| Status | Active |
| Address | Suite 105, 1st Floor, NAHCO Complex, International Airport, Ikeja, Lagos State, Nigeria |
| Phone 1 | +234 806 541 4793 |
| Phone 2 | +234 701 937 3586 |
| Email | holaogunshola2@gmail.com |
| Director | Ayoola Ola Sunday |

---

## Assumptions & Notes

- **Contact form**: The enquiry form on `contact.html` is a front-end HTML form only — no backend or email handler is connected. A service such as Formspree, Netlify Forms, or a custom server-side handler would need to be integrated for live form submission.
- **Images**: All image assets are bundled in `img/` inside `hollafly-site/`. No references to the parent `template/` directory remain.
- **Favicon**: Custom HOLLAFLY favicons are in `img/logos/` (favicon.png, favicon-16.png, favicon-32.png, favicon-64.png).
- **Jarallax**: Used on the homepage hero only. Inner pages use a static `bg-img cover-background` banner with `data-overlay-dark` attribute to avoid parallax dependency on inner pages.
- **Navigation**: Simple flat 5-link nav — no dropdowns. Active page is marked with `class="active"` on the `<li>` element.

---

## Navigation / Header Color Fix

**Symptom:** On inner pages (About, Services, Rates, Contact), non-active menu items were invisible or hard to see — white text on a white/transparent header background.

**Root cause:**  
The template's `plugins.css` sets `.header-style1 .navbar-nav > li > a { color: #fff }`, making all nav links white — designed for use over a dark hero/banner background. The JavaScript in `main.js` adds a `scrollHeader` class to `<header>` when the user scrolls past 50px, at which point the navbar gains a white background and the links switch to dark navy (`.header-style1.scrollHeader .navbar-nav > li > a { color: #003751 }`).

The home page already worked correctly because the hero section has the `top-position1` class (`margin-top: -96px`), which pulls the dark banner up behind the transparent header, providing the dark background that makes white links visible.

**Inner pages were missing `top-position1`** on their banner sections — so the header sat on a white/transparent background at page load, making white nav links invisible.

**Fix applied:**  
Added the `top-position1` class to the inner-page banner `<section>` in `about.html`, `services.html`, `rates.html`, and `contact.html`. The top padding was also increased from `py-8 py-md-10` (72px/88px) to `pt-14 pb-8 pt-md-16 pb-md-10` (120px/136px top, 72px/88px bottom) to ensure the page title content clears the header (≈96px tall) and appears visibly below it.

**Result:**  
- At page load: transparent header overlaps the dark banner (via `top-position1`), white nav links visible on dark background ✓  
- After scroll: JS adds `scrollHeader`, navbar becomes fixed with white background and dark navy links ✓  
- Active nav item uses the template accent colour (#EB4304 / #F94735) ✓  
- Consistent across all five pages ✓
- **Zone 1**: Source document listed "Gyerbset" — corrected to "Guernsey" (Crown Dependency, English Channel).
- **Rate currency**: All rates are in Nigerian Naira (NGN). Heavy shipment note references "N 25,500 per kilogram" as an approximate per-kg rate for 20 kg+ loads — contact for confirmation is recommended.
