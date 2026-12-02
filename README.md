# causisresearch.com

Static site in `public/` (index.html + assets), served by Cloudflare Workers static assets via `wrangler.jsonc`. No build step.

Every push to `main` deploys automatically.

## Put it live (Cloudflare Pages, free)
1. dash.cloudflare.com → Workers & Pages → Create → Pages → **Upload assets**.
2. Drag in this folder (index.html + assets). Name the project `causisresearch`.
3. Project → **Custom domains** → add `causisresearch.com` and `www.causisresearch.com`.
   Cloudflare shows the DNS records to set; if the domain's DNS is already on Cloudflare it does this for you.
4. In Framer, unpublish or remove the custom domain so it stops claiming causisresearch.com.
   The `aitia.` and `merge.` subdomains have their own DNS records and are not affected.

Vercel or Netlify work the same way (drag-and-drop deploy, then add the domain).

## Forms (Talk to us + Request Early Access)
1. Create a free form at formspree.io with hello@causisresearch.com as the recipient.
2. Open `index.html`, find `const FORM_ENDPOINT = '';` near the top of the script, and paste the form URL:
   `const FORM_ENDPOINT = 'https://formspree.io/f/xxxxxxx';`
3. Re-upload. Each submission arrives as an email with a `form` field (`talk-to-us` or `early-access`),
   the selected topics, and a subject line like "Talk to us: Investment, Pilot / evaluation · Acme".

Until FORM_ENDPOINT is set, both forms open a pre-filled email to hello@causisresearch.com instead.

## Editing copy
All text is plain HTML in `index.html`. Search for the sentence and change it.
