# Maitreya School website

Next.js 16 + TypeScript + Tailwind 4. Static pages (fast, search-friendly), one small API route for enquiries, a no-code CMS at `/admin`.
Design and SEO rationale: `docs/01-strategy.md`.

## 1. Run it on your computer
1. Install Node.js 22 (nodejs.org).
2. In this folder: `npm install`
3. `cp .env.example .env.local`
4. `npm run dev`, then open http://localhost:3000

Yellow **⚠** markers show everything still missing. They never appear on the live site.

## 2. What you must supply before launch
Run `npm run launch-check` for the live list. In short:
- **Facts** (`content/school.json`, or via the CMS): street address, PIN, phone, WhatsApp, email, Google Maps embed link, principal's name and message. Founding year: the old site has conflicting information, so fill it in, then tick "verified".
- **Board and recognition wording.** No board is mentioned anywhere on the site. Parents will ask, so decide the exact, accurate sentence and put it in "recognitionStatement". Never imply an affiliation you do not hold.
- **Real photographs** in Gallery (12 or more), and real facilities in Facilities.
- **Verify the copy about teaching.** I wrote the stage pages (`src/content/copy.ts`) from your philosophy. The principal must read each and delete anything that is not actually practised. Also confirm: Nursery and Kindergarten exist, and the class ranges for Primary, Middle and Secondary.
- Fees, eligibility and deadlines are left blank on purpose.
- Testimonials: add only real ones, with the parent's permission.
- The three journal articles are general parenting guidance; read them and edit freely.
- `/privacy` is a draft; have it reviewed.

## 3. Enquiries (important)
The form posts to `/api/enquiry`, which forwards to **`ENQUIRY_WEBHOOK_URL`**. Point it at an n8n Webhook node (fits your existing CRM) or a Google Apps Script. Payload (JSON): `parentName, phone, classInterest, childName, contactMethod, source, page, submittedAt`. Optionally set `ENQUIRY_WEBHOOK_SECRET` and check the `X-Webhook-Secret` header in n8n. If the webhook is missing in production, the form shows an error instead of silently losing the enquiry.
Spam protection: hidden honeypot, minimum fill time, 5 submissions per 10 minutes per IP (in-memory; resets on redeploy). For heavy spam, add Cloudflare Turnstile.

## 4. Deploy (recommended: Vercel, free tier is enough)
1. Put this folder in a private GitHub repo.
2. vercel.com > Add New Project > import the repo.
3. Add the environment variables from `.env.example` (at least `NEXT_PUBLIC_SITE_URL`, `ENQUIRY_WEBHOOK_URL`, `NEXT_PUBLIC_GTM_ID`).
4. Deploy. First check the `*.vercel.app` preview (preview deployments are automatically hidden from Google). To see the ⚠ markers there, set `NEXT_PUBLIC_SHOW_PLACEHOLDERS=true`.
5. Back up the old site, then add `www.maitreyaschool.com` under Project > Domains and update DNS as Vercel instructs. Add the bare domain too; it redirects to www. HTTPS is automatic.
6. After launch: add the site in Google Search Console, submit `https://www.maitreyaschool.com/sitemap.xml`, and update your Google Business Profile to this URL.

**Old `.co.in` domain:** the code redirects nothing from it. Once you confirm who controls it, set up a redirect to the new site at that domain's DNS/host.

## 5. Editing content without code
Visit `/admin` on the site. Edit school facts, admissions text, journal articles, gallery, events, announcements, testimonials, facilities. Each save is committed to GitHub and the site rebuilds in about a minute. Edits go through Draft > In review > Ready.
**One-time setup (not tested here):** in `public/admin/config.yml` set `repo:` to your GitHub repo. Because Vercel has no login service, CMS login needs a small GitHub OAuth proxy (search "Decap CMS external OAuth client", or host on Netlify, which provides it). Until that is done, you can edit the files in `content/` directly on github.com, which does the same thing.

## 6. Analytics
Create a GTM container; set `NEXT_PUBLIC_GTM_ID`. In GTM add a GA4 configuration tag, and GA4 event tags triggered by these custom events: `whatsapp_click`, `phone_click`, `email_click`, `form_submit`, `admission_page_view`, `directions_click`, and the `cta_*` events.

## 7. Tests I ran
Production build (26 static pages); lint and TypeScript clean; crawled every internal link (19 pages, none broken); one H1, unique title and description, canonical and Open Graph on every page; JSON-LD parses; sitemap matches the crawl; robots.txt; custom 404; no horizontal scroll at 390 px; mobile menu; enquiry form end to end against a mock webhook (valid, honeypot, too-fast, bad phone, bad class, rate limit).
**Not done (needs the live site):** PageSpeed Insights / Core Web Vitals, Google Rich Results Test, and screen-reader testing. Run PageSpeed on the preview URL once you have real photos, since photos are what will move the score.


## Added in the final round

- **WhatsApp enquiries.** Every Enquire button and the form open WhatsApp to the number in `content/school.json` (`whatsapp`). The form fills a message with the parent's details. If `ENQUIRY_WEBHOOK_URL` is set, the same details are also sent there quietly.
- **Admissions open.** Controlled by `admissionsOpen` in `content/school.json`. Set it to `false` to remove every "admissions open" cue. Add a session such as "2027-28" in `admissionsSessionNote`.
- **Photos.** Gallery photos live in `public/photos` and are listed in `content/gallery.json`. Facility photos are listed in `content/facilities.json` (several per facility). Add new ones there, or through the CMS at `/admin`.
- **SEO pages.** `/best-play-school-in-deoghar`, `/best-school-in-deoghar`, `/school-near-me-deoghar` (text in `src/content/guides.ts`).
- **AI crawlers.** `/llms.txt`, and `robots.txt` names the major search and AI bots as allowed.

## SEO, speed and launch round (Dec 2026)

- **Docs:** `docs/02-seo-keyword-map.md` (keyword to page map), `docs/03-migration-plan.md` (301s), `docs/04-search-console-and-checklist.md` (Search Console, GTM/GA4 events, Google Business Profile, post-launch checklist), `docs/05-content-roadmap.md`.
- **Redirects:** `content/redirects.json` holds old-URL to new-URL pairs (currently guesses). Replace with the real list from the old site, then rebuild.
- **New env var:** `NEXT_PUBLIC_GSC_VERIFICATION` (Search Console HTML-tag code). Others: `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_GTM_ID`, `ENQUIRY_WEBHOOK_URL`.
- **Facilities photos:** each entry in `content/facilities.json` has a `photos` list. Add real photos there (or at `/admin`).
- **Speed:** fonts are self-hosted in `public/fonts`; the animation library was removed; below-the-fold sections use `content-visibility`.
- **Before deploying:** build with `NEXT_PUBLIC_SHOW_PLACEHOLDERS=false` and run `npm run launch-check`.
- **Last measured (Lighthouse, simulated mobile, local production build):** home 93 to 98 performance, 100 accessibility, 100 best practices, 100 SEO; LCP about 0.9 s. Re-test on the live site with PageSpeed Insights.
