# Bootslander: Bootstrap 5 Landing Page Template (Live Demo)

A live, customised demo of **Bootslander**, the free **Bootstrap 5 landing page template** by BootstrapMade. It is a responsive one-page site for startups, apps and web agencies, built with HTML, CSS and JavaScript, and it has a working contact form.

**Live demo:** https://bootslander.fluxwright.co

[![Bootslander Bootstrap 5 landing page template hero section](https://bootslander.fluxwright.co/assets/img/og-image.jpg)](https://bootslander.fluxwright.co)

Bootslander is a free Bootstrap 5 landing page template for startups, apps and web agencies. This repo holds a customised version: web-agency copy in place of the placeholder text, a contact form that sends real email, and SEO metadata. Abdullah Malik at [Fluxwright](https://www.fluxwright.co) deployed it on Cloudflare Workers.

## Features

- **Hero** with animated SVG waves and a GLightbox video popup
- **About**, **features** and **stats** (PureCounter animated counters)
- **Process** (four-step details), **portfolio gallery** with lightbox
- **Testimonials** slider (Swiper), **team** cards and three **pricing** plans
- **FAQ** accordion and **contact form** (emails through the Fluxwright mail relay via `assets/js/fw-contact.js`)
- Footer with newsletter field, plus a blank `starter-page.html`
- AOS scroll animations; fully responsive Bootstrap 5.3 layout

## How it works

`index.html` is a static one-page site. Its styles live in `assets/css/main.css`, with CSS variables for colours and fonts at the top. `assets/js/main.js` runs the mobile nav, scroll spy, preloader, AOS, GLightbox, Swiper, PureCounter and the FAQ toggle. The original template posts forms to a PHP handler, which static hosting can't run. In this demo, `fw-contact.js` sends the contact form to the Fluxwright mail relay instead.

## Tech stack

- HTML5, CSS3, Bootstrap 5.3, vanilla JavaScript
- AOS, Swiper, GLightbox, PureCounter, Bootstrap Icons
- Roboto, Poppins and Raleway fonts
- Hosting: Cloudflare Workers static assets (`wrangler.jsonc`)

## Getting started

```bash
git clone https://github.com/MalikAbdullahhh/Bootslander.git
cd Bootslander
# open index.html in a browser, or serve the folder:
npx serve .
```

Deploy to Cloudflare Workers with `npx wrangler deploy` (config on the `cloudflare-revamp` branch).

## FAQ

**What is Bootslander?**
Bootslander is a free Bootstrap 5 landing page template by BootstrapMade for startups, apps and web-design agencies. This demo was customised and deployed by Abdullah Malik at Fluxwright.

**Which sections does the Bootslander landing page include?**
Hero, about, features, stats, process, portfolio gallery, testimonials, team, pricing, FAQ, contact form and footer with newsletter, plus a blank starter page.

**Does the Bootslander contact form work?**
Yes. On this demo the contact form is connected to the Fluxwright mail relay, so messages are emailed. The original template expects a PHP mail handler.

**What is Bootslander built with?**
Bootstrap 5.3, HTML5, CSS3 and vanilla JavaScript, with AOS, Swiper, GLightbox, PureCounter and Bootstrap Icons.

**Is the Bootslander template free to use?**
Yes, under BootstrapMade's licence, which requires keeping the "Designed by BootstrapMade" credit link. The team, testimonials, prices and address in this demo are placeholder content.

**How do I run or deploy this Bootslander demo?**
Open `index.html` or serve the folder with any static server. Deploy with `npx wrangler deploy`.

## Credits and licence

- Template Name: Bootslander
- Template URL: https://bootstrapmade.com/bootslander-free-bootstrap-landing-page-template/
- Author: [BootstrapMade.com](https://bootstrapmade.com)
- License: https://bootstrapmade.com/license/

---

Built by [Abdullah Malik](https://abdullahmalik.work) · [Fluxwright](https://www.fluxwright.co)
