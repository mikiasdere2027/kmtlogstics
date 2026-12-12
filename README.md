# KMT Logistics website

Static marketing site built from the Claude Design file `KMT Logistics Site v3`.
No build step: everything that gets deployed lives in `public/`.

```
public/                 ← deploy this folder
  index.html            ← home page (with the contact form)
  freight.html  dispatch.html  eld.html  lease-to-own.html  mc-startup.html  ← service pages
                        (freight.html has the freight quote form at #quote)
  404.html              ← branded not-found page (absolute /assets paths; served by Vercel)
  sitemap.xml           ← for Google; robots.txt points to it
  robots.txt
  assets/css/styles.css
  assets/js/main.js     ← contact form (interest pills, validation, submit)
  assets/img/favicon.svg
api/contact.js          ← Vercel function: emails contact + freight-quote requests via Resend,
                          sends the visitor a confirmation; GET shows setup status
api/_email.js           ← branded HTML email layout (preview: design-source/email-preview.png)
design-source/          ← original Claude Design export (not deployed)
netlify.toml            ← Netlify: publish = public
vercel.json             ← Vercel: outputDirectory = public
```

All links are relative, so the site works opened straight from disk (double-click
`public/index.html`) and on any host. On Vercel, `cleanUrls` also serves `/freight` for
`freight.html`. The header and footer are repeated in every page — edit all six when they change.
Service pages link to the home form as `index.html?interest=Dispatch#contact` to preselect the interest.

## Preview locally

```bash
npx serve public
```

## Deploy

- **Vercel:** import the repo; `vercel.json` already points at `public/`.
- **Netlify:** import the repo, or drag the `public/` folder onto app.netlify.com/drop.
- **GitHub Pages / any static host:** upload the contents of `public/`.

## Analytics

Every page loads Vercel Web Analytics (`/_vercel/insights/script.js`, cookie-free). Turn it on once in
Vercel → project → **Analytics** → Enable. Until then the script just does nothing.

## Before going live

1. **Contact details:** verify the phone `(346) 586-1298` / `tel:3465861298` and
   `info@kmtlogisticsllc.com` in `public/index.html` before going live.
2. **Contact form:** the form posts to `/api/contact`, which sends a branded email through
   Resend (free: 3,000 emails/month). Hosting must be Vercel (the function doesn't run on Netlify
   or GitHub Pages). In Vercel → Project → Settings → Environment Variables, add:
   - `RESEND_API_KEY` — from resend.com → API Keys
   - `CONTACT_TO` — inbox for inquiries (defaults to info@kmtlogisticsllc.com)
   - `CONTACT_FROM` — e.g. `KMT Website <website@kmtlogisticsllc.com>` once the domain is verified
     in Resend. Until then leave it unset: Resend's test sender `onboarding@resend.dev` only
     delivers to the email address the Resend account was created with.
3. **Photos:** AI-generated images live in `public/assets/img/` (hero-highway, freight-truck,
   dispatch-desk, lease-tractor, support-dispatcher). Swap in real KMT photos by replacing
   those files with the same names.
