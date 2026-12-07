# Dee the Samaritan Charity Foundation — website

DMS Works project **DMS005**. Static site (HTML/CSS/JS), hosted on Netlify.

## Structure
- `index.html`, `about.html`, `programmes.html`, `gallery.html`, `testimonials.html` (Stories), `faqs.html`, `contact.html`, `support-us.html`
- `thank-you.html` — contact form success page · `404.html` — not-found page
- `css/style.css` — design system (indigo `#262161` from the logo, cream, gold, Playfair Display + Open Sans)
- `js/main.js` — sticky header, mobile menu, FAQ accordion, gallery lightbox, scroll reveal
- `assets/images/` — logo (`logo-mark.svg`, `logo-full.svg`), favicons, social share image, photo placeholder

## Netlify setup
1. Add new site → import `DMS-Works/DSCF` → publish directory `.` (no build command).
2. **Forms → Form notifications → Email notification** → `Deethesamaritanmother@gmail.com` for the `contact` form.

## Adding photos
Photo spots are `<div class="photo ...">` placeholders. Put the image in `assets/images/`, then inside the div
replace the `<span class="photo__label">…</span>` with `<img src="assets/images/NAME.jpg" alt="Describe the photo">`
and remove the div's `role` and `aria-label`. Gallery images: swap `placeholder.svg` for the real file.

## Still needed from Dorcas (search the code for `TODO` and `[`)
- [x] Home hero photo: outreach photo with children chosen by Dorcas (7 Dec 2026); Teen Mothers feature box: Esther's photo (2 Dec 2026). Swap in new teen-mum photos from Dorcas when they arrive
- [x] Netlify Forms: form detection switched on and email notification to Deethesamaritanmother@gmail.com added (2 Dec 2026). Gmail inbox must confirm Netlify's verification email before notifications are sent
- [ ] Gallery: 4 real photos for now (Shakirah, Esther, Malita Isha, Kilisiru); empty tiles removed 2 Dec 2026. Add new field photos from Dorcas
- [x] Google Search Console: deethesamaritan.org verified (keep the google-site-verification TXT record in Cloudflare) and sitemap submitted (2 Dec 2026). Add Dorcas as an owner later
- [x] WhatsApp back (2 Dec 2026) on Dorcas's UK line; Uganda call numbers for Dorcas and Asiimwe on the Contact page (Dorcas's choice)
- [ ] Photos & videos (+ Luganda subtitle translations)
- [x] Address for the Google Map (About + Contact): office at Kitemu Central, Kyengera, Wakiso; P.O. Box 209871 Kampala GPO (2 Dec 2026)
- [ ] Gift amounts `[£ amount]` (Home, Programmes, Support Us)
- [ ] Donation platform decision → replace the "Online giving is coming soon" card on Support Us
- [x] Funding proposal PDF → `assets/docs/dscf-funding-proposal.pdf` (contact email added on the last page, 23 Nov 2026)
- [x] Full beneficiary stories (Shakirah, Esther, Malita Isha) + Kilisiru article (added 23 Nov 2026, plus Elvis)
- [x] Team: Dorcas and Asiimwe for now (third card removed 23 Nov 2026). Communities line on About now general (Kilisiru / Kitemu, Kyengera)
- [x] Registration: CBO Reg. No. WCBO/26/159 (Wakiso District, expires 8 Feb 2028, renew before then) + URSB company name. Company number not shown (not required)
- [ ] Confirm drafted values and FAQ answers marked `[Dorcas to confirm …]`
- [x] Domain: deethesamaritan.org (Cloudflare, 2 Dec 2026). sitemap.xml, canonical + og:url, absolute og:image and the website address on the funding proposal all added
- [x] deethesamaritan.org connected (Cloudflare CNAMEs @ and www → dscf.netlify.app, DNS only), primary domain on Netlify, HTTPS live (2 Dec 2026)

Scripture: NKJV (copyright notice in the footer).
