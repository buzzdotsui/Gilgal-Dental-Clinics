# Gilgal Dental Clinics: Production Readiness & Reconciliation Report

**Date:** 2026-12-16
**Authoritative project:** Website B, the Next.js app in `gilgal-dental/`, previewed at https://gilgal-dental.vercel.app/
**Intended production domain:** https://gilgaldentalclinic.com
**Mode:** Inspect, compare and report only. **No source files, packages, deployments, DNS or server files were changed.**

Labels used throughout:
- **[VERIFIED]** = confirmed by reading code, running commands, or fetching the live preview.
- **[ASSUMPTION]** = inferred, not confirmed.
- **[RECOMMENDATION]** = proposed action, awaiting approval.

> **Note on the previous task ("Master Prompt 2"):** it was interrupted during inspection. **None of its changes were applied.** The source tree is unchanged since commit `2f4707b` (2026-09-19). `git status` shows only the untracked report files.

---

## 1. Actual Project Architecture [VERIFIED]

| Layer | Finding |
|---|---|
| Framework | Next.js **16.3.5**, App Router, Turbopack build |
| Language / UI | TypeScript 5.9, React 19.2.8, Tailwind CSS v4.3, Framer Motion 13.4, Lucide React 1.46, clsx |
| Rendering | 21 prerendered static/SSG routes + **1 dynamic route** (`POST /api/appointment`) |
| Data | Static TypeScript modules in `lib/data/` (clinic info, dentist, services, FAQs, testimonials). **No database, no CMS, no auth** |
| Images | `next/image` with the default optimizer (AVIF/WebP). Source files in `public/images/` (76 MB) |
| Fonts | `next/font/google` (self-hosted at build time) |
| SEO | Metadata API, `sitemap.ts`, `robots.ts`, `opengraph-image.tsx`, JSON-LD (`Dentist` on every page, `FAQPage` on `/faqs`) |
| Security headers | `next.config.ts` `headers()`: nosniff, X-Frame-Options, Referrer-Policy, Permissions-Policy, X-XSS-Protection |
| Env vars | **None read by the code** (`process.env` appears nowhere in `app/`, `components/`, `lib/`) |
| Runtime requirement | Node.js **>= 20.9.0** (`next` engines field) |
| Source control | GitHub `buzzdotsui/Gilgal-Dental-Clinics`, branch `main` @ `2f4707b`. **Local = remote** (`git ls-remote` matches) |

---

## 2. Local vs Vercel Comparison [VERIFIED]

Method: I fetched all 15 public pages plus `robots.txt`, `sitemap.xml`, `/opengraph-image` and a 404 URL from Vercel. I compared their visible text, `<head>` metadata and all `href`s against the local production build (`.next/server/app/*.html`).

| Route | HTTP | Visible text vs local | Metadata vs local |
|---|---|---|---|
| `/` | 200 | identical (200/200 text nodes) | identical |
| `/about` | 200 | identical | identical |
| `/services` | 200 | identical | identical |
| `/services/general-dentistry` | 200 | identical | identical |
| `/services/implant-dentistry` | 200 | identical | identical |
| `/services/cosmetic-dentistry` | 200 | identical | identical |
| `/services/orthodontics` | 200 | identical | identical |
| `/services/restorative-dentistry` | 200 | identical | identical |
| `/services/childrens-dentistry` | 200 | identical | identical |
| `/services/laser-teeth-whitening` | 200 | identical | identical |
| `/our-dentist` | 200 | identical | identical |
| `/testimonials` | 200 | identical | identical |
| `/faqs` | 200 | identical | identical |
| `/book-an-appointment` | 200 | identical | identical |
| `/contact` | 200 | identical | identical |
| `/robots.txt`, `/sitemap.xml`, `/opengraph-image` | 200 | same content (sitemap `lastmod` 2026-09-19) | n/a |
| `/does-not-exist` | **404** (branded page) | n/a | n/a |

- **Only difference found:** the favicon cache-busting hash. That's a build artefact, not a content difference.
- **Conclusion:** the Vercel preview was built from the same commit as the local source. The edge cache `Age` header (~20 days) shows the cache was last filled around late November. There are **no unpublished local changes** and no content found only on Vercel.
- **Navigation/footer:** all 19 internal links on the fetched pages return 200. **No broken internal links.**
- **Not verified:** visual and responsive layout, and animations. These need a real browser. The HTML/CSS is identical, so rendering should match, but you planned to do visual QA yourself.

---

## 3. Confirmed Website Identity & Content

| Item | Value on the new website [VERIFIED] | Status |
|---|---|---|
| Business name | **Gilgal Dental Clinics** (104 occurrences) | ✅ matches your reference |
| Location | 2 Olawale Daodu Road, off Kingsway Road, Ikoyi, Lagos, Nigeria | ✅ |
| Principal Dentist | Dr. Osaze Ugbo | ✅ |
| Primary phone / WhatsApp | +234 809 990 6233 (`wa.me/2348099906233`) | ✅ |
| Email | gilgaldentalclinics@gmail.com (plus osazeugbo@gmail.com) | ✅ |
| Implants | 200+ | ✅ |
| **Experience** | **26+ years**, shown everywhere on the site (local **and** Vercel). **Zero** occurrences of "17" on any deployed page | ⚠️ **CONFLICTS with your brief (17+)** |

### ⚠️ Experience-figure discrepancy (needs your decision)
- Your brief says the preview shows **17+ years**. Verification shows it actually shows **26+ / 26 years**, in 15 places:
  - `app/layout.tsx`: description, OG, Twitter
  - `app/our-dentist/page.tsx`: description, OG
  - `components/about/AboutWhyChoose.tsx`
  - `components/home/DoctorPreview.tsx`: 2 places
  - `components/home/Hero.tsx`
  - `components/home/RestorativeSpotlight.tsx`: 2 places
  - `components/home/TrustStats.tsx`
  - `lib/data/dentistData.ts`: 2 places
  - `lib/data/faqsData.ts`
  - `lib/data/servicesData.ts`
- The only "17+" in the project is in the developer README (`gilgal-dental/README.md`, line 451). It isn't shown on the website.
- Context only, not a source of truth: the 2017 site said "17 years experience". Nine years on, that would be about 26 in 2026, so the two figures may both be right for their dates. **The clinic must confirm the current figure.** Nothing will be changed until then.

### Name vs domain
"Gilgal Dental Clinic" (singular) appears only inside patient testimonial quotes (`app/testimonials/page.tsx`, `components/home/TestimonialsPreview.tsx`, `lib/data/testimonialsData.ts`). Those are verbatim patient words and should stay unchanged. Brand **Gilgal Dental Clinics** with domain **gilgaldentalclinic.com** is fine as long as structured data `url` uses the real domain.

---

## 4. Security Audit Status [VERIFIED]

`npm audit` (production deps), run on the unchanged lockfile:

| Package | Severity | Direct? | Fix | Notes |
|---|---|---|---|---|
| `next` 16.3.5 | **Critical** | yes | **16.5.2** (current `latest`, same major) | RCE in Image Optimization (SVG) and `next/og` ImageResponse, SSRF in image optimizer, SSG/ISR cache poisoning in self-hosted apps, Server Actions DoS, and others |
| `sharp` < 0.35.5 | High | transitive (via next) | `npm audit fix` | librsvg CVE |
| `source-map-js` <= 1.2.1 | High | transitive | `npm audit fix` | DoS |
| `semver` 7.0–7.8.5 | Moderate | transitive | `npm audit fix` | ReDoS |

- **Status: UNRESOLVED.** This blocker is still open.
- **Exposure:** the site uses `next/image` (default optimizer) and `next/og` (`opengraph-image.tsx`), so the critical image and OG advisories apply directly to this app, both on Vercel and on any self-hosted Node server.
- Peer compatibility of `next@16.5.2`: React `^19`, Node `>=20.9`. **Compatible** with the current React 19.2.8 / TS 5.9 / Tailwind 4 setup. `eslint-config-next@16.5.2` is available.

---

## 5. Appointment System Diagnosis [VERIFIED]

### Traced flow
```
AppointmentForm.tsx (4 steps, client validation per step)
  └─ Step 4 "Submit Request" -> submitAppointment(data)         lib/appointment/submitAppointment.ts
       └─ fetch POST /api/appointment (JSON)
            └─ route.ts: rate-limit (3 per 15 min per IP, in memory)
                         -> content-type / 16 KB size checks
                         -> honeypot ("website") -> silent 200
                         -> server validation (allow-listed service and time, Lagos-timezone future date)
                         -> return { success: true }   <-- NOTHING ELSE HAPPENS
       └─ success -> AppointmentSuccess: "Request received ... We'll contact you to confirm"
       └─ failure -> AppointmentError: retry / WhatsApp / call
```

- **No email is sent, nothing is stored, nothing is logged, no webhook fires.** The comment at `route.ts` line 218 confirms that delivery was left for a later integration.
- **Confirmed live on Vercel:** `GET /api/appointment` returns 405. An empty `POST` returns 422 with field errors. The endpoint is deployed and active. A valid submission **would return success with the data discarded**. I didn't send one, to avoid false records.
- **Patient impact:** the patient is told "Your appointment request has been received", but the clinic never receives it. This is the most serious functional issue on the site.
- Secondary findings:
  - Client phone regex allows 7–20 characters and the server allows 7–25 (harmless).
  - The in-memory rate limiter doesn't persist across serverless instances on Vercel or restarts on Passenger (acceptable for this traffic).
  - `buildWhatsAppUrl()` in `lib/data/clinicInfo.ts` produces `wa.me/+2348099906233`. WhatsApp's documented format is digits only, without `+`. Other components hard-code the correct `wa.me/2348099906233`.

### [RECOMMENDATION] Safest production implementation
**Server-side email delivery, keeping the existing UI and API contract unchanged:**
1. Add `lib/email/sendAppointmentEmail.ts` using **Nodemailer** (one new dependency) over **SMTP**. Use a mailbox created in the existing cPanel account, e.g. `appointments@gilgaldentalclinic.com`. The domain's MX already points at that server, so no third-party account is needed, and it works from both Vercel and cPanel.
   - Alternative: Resend (HTTP API, no SMTP ports). It needs an account plus DNS verification records.
2. In `route.ts`, replace the bare `return success` with: send the email to `APPOINTMENT_NOTIFICATION_TO` (the clinic Gmail). Set `replyTo` to the patient's email. **Fail closed:** if sending fails, return 502, so the existing `AppointmentError` screen (WhatsApp / call fallback) appears instead of a false success.
3. Credentials go only in server env vars: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `APPOINTMENT_NOTIFICATION_TO`. Never use the `NEXT_PUBLIC_` prefix. Never log patient data.
4. Small copy fix in `AppointmentSuccess.tsx`: "Your request has been **sent** to the clinic. We'll contact you to confirm", only shown after a confirmed send.
5. Deliverability: confirm SPF/DKIM are enabled in cPanel > Email Deliverability for `gilgaldentalclinic.com`, or mail to Gmail may land in spam.

The four-step form, validation, animations and success/error screens all stay as they are. A WhatsApp-only flow (from the previous prompt) is a valid **interim** fallback if SMTP credentials can't be provided in time.

---

## 6. Domain & SEO Diagnosis [VERIFIED]

`gilgaldentalclinics.com` (with **s**) **doesn't resolve** (DNS lookup fails). Every SEO reference currently points at it, **on the live Vercel preview too**:

| Surface | Current value | Files |
|---|---|---|
| `metadataBase` + root OG url | `https://gilgaldentalclinics.com` | `app/layout.tsx` (lines 48, 55) |
| Canonical tags (all 15 pages) | derived from `metadataBase`, so wrong domain | via `app/layout.tsx` |
| OG `url` per page | wrong domain | `app/about`, `book-an-appointment`, `contact`, `faqs`, `our-dentist`, `services`, `services/[slug]`, `testimonials` (`page.tsx` each) |
| OG / Twitter image URLs | `https://gilgaldentalclinics.com/opengraph-image?...` | via `metadataBase` |
| Sitemap (15 URLs) | wrong domain | `app/sitemap.ts` (line 4) |
| robots.txt `Sitemap:` | wrong domain | `app/robots.ts` (line 12) |
| JSON-LD `@id`, `url` | wrong domain | `components/seo/StructuredData.tsx` (lines 8, 10) |
| Docs | `appointments@gilgaldentalclinics.com` | `gilgal-dental/README.md` (line 292) |

- **Total: 14 code occurrences in 12 files, plus 1 in the README.** Internal links are all relative (`/about` etc.), so they're correct. No references to `vercel.app` exist in the source, so nothing confuses the preview domain with production.
- Other SEO checks (all pages):
  - Exactly one `<h1>` per page, unique titles and descriptions, and all `<img>` have `alt`. ✅
  - The homepage description is 219 characters, longer than the ~160 that appears in search results. Minor.
  - The Vercel preview is indexable, with canonicals pointing to the dead domain. Once production is live, the `*.vercel.app` host should be `noindex` or redirect to production.

### [RECOMMENDATION] Centralized domain config
Create `lib/site.ts` with `export const SITE_URL = "https://gilgaldentalclinic.com";`. Then:
- use it in `metadataBase`, `sitemap.ts`, `robots.ts` and `StructuredData.tsx`
- use **relative** OG urls on pages (e.g. `url: "/about"`), which `metadataBase` resolves automatically

After that, the domain lives in one place.

---

## 7. Performance & Production Quality

| Area | Finding | Label |
|---|---|---|
| Image delivery | `next/image` serves AVIF: a 2.37 MB source PNG goes out as 60–87 KB, and the hero image is preloaded. **Good on Vercel** | VERIFIED |
| Source image weight | `public/images` = **76 MB**. 17 files > 1 MB, the largest **12 MB** (`childrens-dentistry.jpg`, in 2 copies). On self-hosted Node, every first resize runs `sharp` on these files, which is CPU/RAM-heavy under cPanel limits | VERIFIED / risk |
| Unused assets | 7 files (~17 MB) not referenced anywhere: `images/childrens-dentistry.jpg`, `dental-examination.png`, `braces.webp`, `dental-equipment.jpeg`, `hero/group-picture.png`, `hero/slideshow-2.png`, `hero/slideshow-3.png` | VERIFIED |
| JavaScript | Homepage loads 13 static chunks, **~273 KB compressed** total (Framer Motion is a significant share). Acceptable, could be lighter | VERIFIED |
| Fonts | Self-hosted woff2, `display: swap` | VERIFIED |
| Core Web Vitals / Lighthouse | **Not measured.** Needs a browser run (PageSpeed Insights on the preview) | — |
| Accessibility | Skip link, labelled form fields with `aria-invalid` / `aria-describedby`, reduced-motion support, `alt` on all images | VERIFIED (code-level) |
| Security headers | Present on Vercel. Vercel also adds HSTS. **No Content-Security-Policy.** `X-XSS-Protection` is obsolete. When self-hosted, `X-Powered-By: Next.js` is sent unless `poweredByHeader: false` is set, and HSTS must be added at Apache | VERIFIED / RECOMMENDATION |
| Error handling | Branded `not-found.tsx` (404 verified) and `error.tsx` (logs only the error digest, no stack trace) | VERIFIED |
| Logging | No patient data logged anywhere. No production error monitoring (optional: Sentry) | VERIFIED |
| Lint | 1 warning: unused `clinicInfo` import in `app/testimonials/page.tsx` | VERIFIED (earlier run, code unchanged) |

---

## 8. Hosting Compatibility

| Requirement | Status |
|---|---|
| Host | WhoGoHost / Go54. Nameservers `nsa/nsb.whogohost.com`, server `131.153.147.34`, cPanel on port 2083 **[VERIFIED]** |
| cPanel "Setup Node.js App" (Passenger) | **Unknown for this account [ASSUMPTION].** Go54's knowledge base documents it for cPanel, with requirements: jailed SSH must be requested, and the app must live in a subfolder, not directly in `public_html` |
| Node version | Must offer **>= 20.9** (20 LTS or 22 LTS) in the version selector. **Unverified** |
| SSH | Must be requested from Go54 (per their KB). **Unverified** |
| RAM / CPU limits | `next build` typically needs 1–2 GB. The runtime needs about 150–300 MB plus `sharp` spikes. Shared LVE limits are often around 1 GB, so **don't build on the server** |
| Email | MX = `gilgaldentalclinic.com`, so mail is hosted on this same cPanel. Relevant for SMTP delivery and for any DNS change **[VERIFIED]** |
| PHP / MySQL | Available (the old site uses PHP) but **not needed** by the new site |

---

## 9. Deployment Architecture Recommendation

### Primary: cPanel Node.js App (Passenger) with a standalone build (if Go54 confirms support)
1. Add `output: "standalone"` to `next.config.ts`. Per the Next.js docs, this emits `.next/standalone/server.js`, a minimal server that reads `PORT`, which Passenger supplies.
2. **Build on Linux x64** (GitHub Actions, WSL, or any Linux machine), not Windows. The local `node_modules` only has `@img/sharp-win32-x64`, so image optimization would fail on the server.
3. Package: `.next/standalone/` + `.next/static` copied to `standalone/.next/static` + `public/` copied to `standalone/public`.
4. In cPanel: create the Node app with root `~/gilgal-app` (outside `public_html`), startup file `server.js`, Node 20/22, mode production. Add the SMTP env vars there.
5. Apache `.htaccess` rules above the Passenger block: HTTPS + non-www 301, HSTS, and 301s from the old `*.html` URLs to the new routes.
6. Test on a subdomain (e.g. `new.gilgaldentalclinic.com`) before pointing the main domain at the app. Keep the old site files in a backup folder for instant rollback.

### Fallback: keep it on Vercel (if cPanel Node isn't available or is too limited)
- The app already runs correctly on Vercel. Add `gilgaldentalclinic.com` in Vercel and change **only the web records** (apex A, `www` CNAME).
- **Critical:** MX currently points at the apex name. Before moving the apex, create `mail.gilgaldentalclinic.com` (A record -> `131.153.147.34`) and repoint MX to it, so email keeps working.

### Not recommended
Static export or a PHP/HTML conversion. That would mean losing the image optimizer, moving headers to Apache, and rewriting the API route. **There's no technical need for it** while either option above is available.

---

## 10. Remaining Decisions & Information Required

| # | Needed from | Question |
|---|---|---|
| D1 | Clinic | **Current years of experience:** 26+ (what the site shows) or 17+ (your brief)? |
| D2 | You / Go54 | Does the cPanel plan have **Setup Node.js App** with Node >= 20.9, and **SSH**? What are the RAM/CPU (LVE) limits? |
| D3 | You | Appointment delivery: **SMTP via a cPanel mailbox** (recommended), Resend, or interim **WhatsApp-only**? |
| D4 | Clinic | Which inbox receives appointment requests (`gilgaldentalclinics@gmail.com`?) |
| D5 | You | Approve upgrading `next` / `eslint-config-next` to **16.5.2** and running non-forced `npm audit fix` |
| D6 | You | Approve removing the 7 unused images (~17 MB) and pre-resizing the large sources (no visual change) |
| D7 | You | After go-live: `noindex` the Vercel preview, or keep it as staging only |

---

## 11. Prioritized Implementation Plan (awaiting approval)

| Priority | Task | Files affected | Expected outcome |
|---|---|---|---|
| **P0-1** | Security upgrade: `next` + `eslint-config-next` -> 16.5.2, `npm audit fix` (no `--force`) | `gilgal-dental/package.json`, `gilgal-dental/package-lock.json` | 0 critical/high advisories. Build, type check and lint still pass |
| **P0-2** | Domain fix + centralize | **new** `lib/site.ts`; `app/layout.tsx`, `app/sitemap.ts`, `app/robots.ts`, `components/seo/StructuredData.tsx`, `app/{about,book-an-appointment,contact,faqs,our-dentist,services,testimonials}/page.tsx`, `app/services/[slug]/page.tsx`; `README.md` | Canonicals, OG/Twitter, sitemap, robots and JSON-LD all point to `https://gilgaldentalclinic.com`. Zero occurrences of the wrong domain |
| **P0-3** | Real appointment delivery (SMTP, fail-closed) | **new** `lib/email/sendAppointmentEmail.ts`; `app/api/appointment/route.ts`; `components/appointment/AppointmentSuccess.tsx` (copy only); `package.json`/lock (+`nodemailer`, +`@types/nodemailer` dev) | Every success message corresponds to an email the clinic actually received. Failures show the existing WhatsApp/call fallback |
| P1-1 | Normalize the WhatsApp URL (digits only) | `lib/data/clinicInfo.ts` | `wa.me/2348099906233` used consistently |
| P1-2 | Self-hosting readiness: `output: "standalone"`, `poweredByHeader: false` | `next.config.ts` | Passenger-ready `server.js`, no framework banner |
| P1-3 | Image hygiene: remove 7 unused files, resize sources > 1 MB to max 2400 px | `public/images/**` | `public/` from 76 MB to roughly 10–15 MB, lighter server-side optimization, no visual change |
| P1-4 | Experience figure (after D1) | the 12 files listed in section 3 | One consistent, clinic-confirmed figure |
| P2 | Lint warning, homepage meta description length, optional CSP, Vercel `noindex` | `app/testimonials/page.tsx`, `app/layout.tsx`, `next.config.ts` | Polish |
| P2 | Deployment artefacts: Linux build script/CI, `.htaccess` template | new files only | Repeatable, reviewable deploy package |

---

## 12. Final Deployment Readiness Verdict

| Blocker | Status |
|---|---|
| A. Next.js security vulnerabilities | ❌ **Unresolved** (critical) |
| B. Appointment delivery | ❌ **Unresolved.** The API returns success and discards the data (confirmed live) |
| C. Canonical/SEO domain | ❌ **Unresolved.** All 15 canonicals, the sitemap, robots and JSON-LD point to a non-existent domain |
| Hosting capability | ❓ Unconfirmed (D2) |
| Content identity | ⚠️ Experience figure needs confirmation (D1) |

### **VERDICT: NOT READY**

The site builds cleanly, and the Vercel preview matches the local source exactly. The three code blockers can be fixed in one focused change set (P0-1 to P0-3) without touching the design. After that, plus answers to D1–D4, the project becomes **ready for hosting configuration**.

**No files were modified. Awaiting your approval before implementing any item above.**
