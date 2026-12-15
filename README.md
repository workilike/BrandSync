# BrandSync website

One-page website for **BrandSync**, a creative agency for marketing, UGC content, AI and automation, and web development. It serves clients in India and worldwide.

- Plain HTML, CSS and JavaScript in a single file (`index.html`). No build step, no frameworks.
- Languages: English, Hindi, Arabic (right-to-left) and Spanish.
- Includes: animated showreel with sound, 10 case studies, pricing, FAQ, careers page, booking calendar, legal pages, cookie notice and a floating WhatsApp button.

## Folder structure

```
index.html            the whole website
404.html              page shown for broken links
robots.txt            search engine rules
sitemap.xml           sitemap for Google
.nojekyll             tells GitHub Pages to serve files as they are
assets/
  favicon.svg / .ico / -32.png / -192.png
  apple-touch-icon.png
  og-image.png        image shown when the link is shared (1200x630)
  logo/               logo files (SVG and PNG, light and dark versions)
```

## Publish on GitHub Pages (free)

1. Create a new repository on GitHub, for example `brandsync-website`.
2. Upload everything in this folder to the repository root (drag the files and the `assets` folder into **Add file > Upload files**). `index.html` must be at the top level.
3. Go to **Settings > Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then save.
5. After a minute your site is live at `https://YOUR-USERNAME.github.io/brandsync-website/`.

> Note: on a `github.io/repo-name/` address, the root-relative links in `404.html` (such as `/assets/...`) won't resolve correctly. Once you use a custom domain (below), everything works as intended.

### Use your own domain (for example brandsync.in)

1. Buy the domain from any registrar.
2. In **Settings > Pages > Custom domain**, enter your domain and save. GitHub creates a `CNAME` file for you.
3. At your registrar, add DNS records:
   - For `brandsync.in` (apex): four **A** records pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
   - For `www`: a **CNAME** record pointing to `YOUR-USERNAME.github.io`.
4. Back in **Settings > Pages**, tick **Enforce HTTPS** once it becomes available.

## Before you go live: replace the demo data

Open `index.html` and search for these items.

| Search for | What to do |
|---|---|
| `hello@brandsync.in` | Replace with your real email (appears in forms, contact, legal pages and share tags). |
| `919876543210` and `+91 98765 43210` | Replace with your real WhatsApp number. The first form has no spaces or plus sign (country code + number). |
| `https://brandsync.in` | If your domain is different, replace it everywhere (also in `robots.txt` and `sitemap.xml`). |
| `Sample`, `samples`, `demo` | These mark placeholder content: case studies, team, testimonials, client logos, pricing, FAQ. Replace with real information, then delete the "sample" notes. |
| `[your city]` | Terms of Service: add the city whose courts will handle disputes. |
| `Template text` | Legal pages: have a lawyer review them, then remove this note. |

The 10 case studies are in the JavaScript array named `CS`. Pricing is in the section with `id="pricing"`.

## Make the forms send to your inbox

The forms currently open the visitor's email app or WhatsApp. To receive enquiries directly, use a free form service such as **Formspree** or **Web3Forms**:

1. Create a form on the service and copy its endpoint URL.
2. In `index.html`, find the form handlers (search for `Enquiry form`, `jf` and `bf`) and send the data to that endpoint with `fetch`.

## Add a real booking calendar

The built-in calendar does not know when you are busy. For real availability, create a free **Calendly** or **Cal.com** page and replace the booking page content (`id="book"`) with their embed code, or link the "Book a free call" buttons to your booking page.

## Analytics and cookies

The site currently sets no tracking cookies. If you add Google Analytics, a Meta Pixel or similar, update the **Cookie Policy** page and change the cookie notice to ask for consent first.

## Search engines

After the site is live:
1. Add it to **Google Search Console** and submit `sitemap.xml`.
2. Create a **Google Business Profile**.
3. Check the share preview by pasting your link into WhatsApp or LinkedIn.

## Logo

Files are in `assets/logo/`. Use the SVG files for printing and large sizes, and the PNG files for social media. The mark shows two circles (your brand and your audience) with four dots on an orbit ring (marketing, UGC, AI and web) moving in sync.

## Copyright

© 2026 BrandSync. All rights reserved. Add a license file if you want to share the code openly.
