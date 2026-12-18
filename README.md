# MARR Laser & Skin Clinic Website

The website for MARR Laser & Skin Clinic, Paisley: https://marrlaserandskinclinic.com

It is a static site built with [Astro](https://astro.build). Content (treatments,
prices, team, FAQs, blog, gallery, site settings) is edited in
[Sanity](https://sanity.io) and pulled in when the site is built. The built site
is hosted on Cloudflare Pages.

## What you need

| Service | What it does | Where |
|---------|--------------|-------|
| GitHub | Holds this code. A change merged to `main` publishes the site. | This repository |
| Cloudflare Pages | Builds and hosts the site, and holds the DNS for the domain. | Cloudflare dashboard, **Workers & Pages** |
| Sanity | Content editing (the Studio) and content storage. | https://marr-laser.sanity.studio |
| FormSubmit | Delivers contact form messages by email. No account. | https://formsubmit.co |

Other services the pages load: Google Tag Manager (which carries Google
Analytics, Google Ads and Meta Pixel tags), Cookiebot (cookie banner), Elfsight
(Instagram feed), Phorest (online booking), YouTube (videos) and Google Fonts.

## Running it locally

Requires Node.js 20 or newer.

```bash
npm install
npm run dev
```

The site runs at http://localhost:4321. It reads published content straight
from Sanity, so no keys are needed to run or build it.

To run the Sanity Studio locally as well:

```bash
cp apps/studio/.env.example apps/studio/.env
# set SANITY_STUDIO_PROJECT_ID=r8ooz97i in apps/studio/.env
npm run dev:studio
```

The Studio runs at http://localhost:3333 and asks you to log in to Sanity.

## Commands

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the site locally (port 4321) |
| `npm run dev:studio` | Start Sanity Studio locally (port 3333) |
| `npm run dev:all` | Start both |
| `npm run build` | Build the site for production into `apps/web/dist` |
| `npm run build:studio` | Build Sanity Studio |
| `npm run preview` | Preview the production build locally |

## Deployment

### Website (Cloudflare Pages)

1. In Cloudflare, go to **Workers & Pages** and connect this GitHub repository.
2. Build settings:
   - **Build command:** `npm run build`
   - **Build output directory:** `apps/web/dist`
3. Environment variables (Production). None are secret; all appear in the page source.
   - `PUBLIC_GTM_ID`: Google Tag Manager container ID. Leave unset to disable GTM.
   - `PUBLIC_COOKIEBOT_ID`: Cookiebot Domain Group ID. Enables the cookie
     banner and Google Consent Mode v2. Leave unset to disable the banner.
   - `PUBLIC_CONTACT_FORM_EMAIL` and `PUBLIC_CONTACT_FORM_CC`: optional contact
     form overrides. See [Contact form](#contact-form).
4. Deploy, then add the custom domain under the project's **Custom domains** tab.

Merging to `main` triggers a production deploy. Pull requests get a preview
deploy. A change to an environment variable only applies to **new** deploys, so
trigger a deploy after adding or changing one.

### Rebuild when content is published

The site is static, so new content only appears after a rebuild.

1. In Cloudflare Pages, open the project's **Settings** and create a **Deploy Hook**. This gives you a URL.
2. In Sanity, go to **Manage**, **API**, **Webhooks** and add that URL.
3. Publishing content in Sanity now triggers a rebuild. It takes about a minute.

### Security headers

HTTP headers, including the Content Security Policy, live in
`apps/web/public/_headers`. Cloudflare Pages reads that file from the build output.

- The policy lists every outside service the site may load. A new third-party
  tag, whether added in Google Tag Manager or in code, is **silently blocked**
  until its domain is added to the list.
- Each line in `_headers` has a 2,000 character limit. Cloudflare drops a line
  that is too long without any warning, and the header stops being served.
  After changing the policy, check both of these:
  ```bash
  awk '/^  Content-Security-Policy:/ { print length($0) }' apps/web/public/_headers
  curl -sSI https://marrlaserandskinclinic.com/ | grep -i content-security-policy
  ```
- Do not split the policy over two lines. Cloudflare turns them into two
  separate policies that must both pass.

### Sanity Studio

```bash
cd apps/studio
npx sanity deploy
```

This publishes the Studio to https://marr-laser.sanity.studio. It is only needed
after a change to the content schemas in `apps/studio/src/schemaTypes`.

To give someone access to edit content, go to **Manage**, **Members** in Sanity
and invite them. See `MARR_SANITY_GUIDE.md` for a guide to editing content.

## Contact form

The contact form posts to [FormSubmit](https://formsubmit.co), which emails the
message to the **Contact Email in Sanity Site Settings**. That is the same
address shown on the contact page. After sending, the visitor lands on
`/thank-you/`.

- **Activation:** FormSubmit delivers nothing to an address until someone
  clicks the "Activate Form" link it emails there on the first submission.
  Changing the Contact Email in Sanity therefore needs a new activation. Submit
  the form once and click the link. Until then, enquiries are held for 30 days
  and not delivered.
- **No captcha step:** FormSubmit's reCAPTCHA page is switched off
  (`_captcha=false`). With it on, visitors were taken off the site to an "I'm
  not a robot" page and nothing was sent unless they ticked the box. Spam
  protection is the hidden honeypot field. If spam becomes a problem, move to
  an on-site form with an invisible check, such as Cloudflare Turnstile, rather
  than turning the captcha back on.
- **Testing with your own mailbox:** set `PUBLIC_CONTACT_FORM_EMAIL` to send
  submissions to that address instead, without changing the email shown on the
  site. Use the Preview environment in Cloudflare, or `.env` locally.
- **Copies:** set `PUBLIC_CONTACT_FORM_CC` to copy every submission to a second
  address. Enquiries contain personal data, so only copy them to someone
  entitled to see them.
- **Conversions:** a page view of `/thank-you/` means a message was accepted,
  so it can be used as the lead conversion trigger in Google Tag Manager.
- FormSubmit emails can land in spam. Ask the recipient to mark them "not spam".

## Project structure

```
├── apps/
│   ├── web/                     # The website (Astro)
│   │   ├── astro.config.mjs
│   │   ├── public/              # Static files, logos, _headers
│   │   └── src/
│   │       ├── styles/          # global.css, tokens.css (colours, fonts, spacing)
│   │       ├── lib/             # Sanity client, image helper, content queries
│   │       ├── components/      # Page sections
│   │       ├── layouts/         # BaseLayout.astro
│   │       └── pages/           # One file per page
│   └── studio/                  # Sanity Studio
│       ├── sanity.config.ts
│       └── src/schemaTypes/     # Content types
└── packages/
    └── shared/                  # Shared TypeScript types
```

Reference documents:

- `MARR_DESIGN_SYSTEM.md`: colours, type, components and brand rules.
- `MARR_SANITY_GUIDE.md`: how to edit content in Sanity.

## Tech stack

- **[Astro](https://astro.build)**: static site generator.
- **[Sanity](https://sanity.io)**: headless CMS.
- **Plain CSS**: custom properties from `tokens.css`, no framework.
- **[FormSubmit](https://formsubmit.co)**: contact form delivery, no backend.
- **npm workspaces**: one repository for the site, the Studio and shared types.
