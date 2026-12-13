# HANDOFF

Current repository state. Not a history — see `CHANGELOG.md` for that.

**Last updated:** 2026-12-13

---

## Performance budget restored — 2026-11-25 (PR #50; alert #46 closed 2026-12-13)

- **Cause:** the work gallery (5th home section, far below the first screen) loaded its first three photos eagerly with `decoding=sync` since eaffc44 (2026-09-21): 257 KB downloaded before LCP on every locale. `/ar/` was worst because its font is one 162 KB file (Hebrew 31 KB, English 35 KB).
- **Fix:** every gallery tile is `loading="lazy"` / `decoding="async"` (`ClinicGallery.astro`). Daily perf has passed every run since 2026-11-26. Latest (2026-12-12, median of 3): he 100 · LCP 1.4 s, ar 99 · 2.0 s, en 100 · 1.4 s.
- **Correction:** the 2026-11-24 diagnosis below ("cold-CDN noise") was wrong. The bisection proved motion 14 / Astro 7.4 did not regress LCP, but the slow LCP itself was real; the median-of-3 run after #48 still breached.
- **Follow-ups if `/ar/` drifts:** subset the Arabic font (hash-pinned in `docs/engineering/FONTS.md`; Edit Mode text can use characters a subset drops); bump `lighthouse@12.2.1` in `scheduled-check.yml`, whose LCP-element audit crashes on the runner's Chrome ("frame_sequence"), so alerts cannot name the element.

## Other changes since 2026-11-24

- **#48:** the perf job warms each page, runs Lighthouse 3× per locale and judges the median run (`medianRun` in `scripts/ops/checks.mjs`, unit-tested). `ops-problems.md` is git-ignored.
- **#49:** professional root `README.md` (badges, setup, launch gate, commands, structure, gates, operations, ground rules).
- **#52:** Dependabot minor/patch group (6 updates).
- The #48 and #49 production deploys failed at `actions/deploy-pages` with a GitHub Pages API 500 (build and e2e had passed); #50's deploy 18 min later shipped both. `retry-deploy.yml` re-runs a failed deploy once, automatically, but only for the newest commit on `main`; otherwise the next merge ships everything.

## Production watch: first run — 2026-11-24

- Smoke ✅. Security ❌ was 3 gitleaks false positives (Cloudflare Access's public `ACCESS_AUD`), exempted by fingerprint in `.gitleaksignore` (#47); re-run ✅.
- Perf ❌ (alert #46): single Lighthouse runs on `/he/` `/ar/` read LCP 2.6–3.3 s vs 1.1–1.4 s that morning. A local bisection across 2cb29e3 / de51fb0 (motion 14) / 3b0b36f (Astro 7.4) measured identical LCP (±20 ms), so those upgrades did not regress it. It was concluded the slow run was cold-CDN noise — **wrong, see the 2026-11-25 entry above**.

## Entity disambiguation — written 2026-10-02, landed 2026-11-24 (replaces PR #24)

- Follow-up 2026-11-24: the `WebSite` node now uses the same confirmed-only names (it listed the unconfirmed Arabic spelling on every language since 2026-09-21).

Google showed an unrelated "Dr. Khalil Kanaan" (ENT, Beirut) panel for
"dr khalil kanani", and "Khalil Kanani Jadeidi-Makr" a Kiryat Ata bus stop. Cause: the
Business Profile is named in Hebrew only, `/en/` and `/ar/` are "crawled –
not indexed", and the site's graph never linked the profile. With "dentist"
or "Israel" in the query Google already shows the right profile.

Now (src/lib/schema.ts, src/data/clinic.ts): the one `#clinic` / `#dentist`
entity carries every CONFIRMED spelling as `alternateName` on every
language (`confirmedDoctorNames()`; the Arabic spelling joins automatically
once `doctor.ar` is owner-confirmed), and `sameAs` + `hasMap` point at the
verified profile `GOOGLE_BUSINESS_PROFILE` (Maps CID 475737018590581798,
/g/11p1b5lmfj — structured data only; the visible Google link stays behind
the owner's Edit Mode field). English and Arabic home subtitle and about
intro say "Jadeidi-Makr, Israel". `doctor.en` is owner-confirmed
("Dr. Khalil Kanani"; reconfirmed by the owner 2026-11-24), so it left `ACK_UNVERIFIED`.

Search Console 2026-10-01: `/he/` indexed (crawled 22:01 IDT, canonical as
declared); `/` "alternate page with proper canonical"; `/ar/` and `/en/`
crawled – not indexed (live test: indexable; `/ar/` already requested).
Owner: confirm the Arabic spelling, add Arabic/English to the profile
description, list the Facebook page in Edit Mode.

## Docs organised by type + PRD — 2026-11-24 (branch `docs/organize-by-type`)

- `docs/` is now grouped: `product/` (PRD, content), `engineering/`, `design/`, `legal-security/`, `seo/`, plus the existing `decisions/`, `specs/`, `audits/`, `company/`. Index and tree in `docs/README.md`.
- **`docs/product/PRD.md`** replaces `REQUIREMENTS.md` (moved with history; the must / must-not rules are carried over unchanged) and adds goals and metrics, users, pages and features, key flows and how the site is built.
- All 23 moves used `git mv`; every reference across code comments, scripts, workflows, skills and docs was rewritten (48 files) and a link check finds none broken. Code changes are comment and message strings only.
- `engineering/ARCHITECTURE.md` corrected: the form uses the relay (not WhatsApp-only), the Workers are listed, the directory map matches the tree, the dead `lib/env.ts` note is gone. DEPLOYMENT / SECURITY drift remains a backlog item.

## Company kit + DevOps watch — 2026-11-24 (merged, PR #34)

- **Company kit (pro-build, Existing project track):** `BUILD-STATE.md` (stage, backlog, decisions, deploy log D-001–D-004, risks), `docs/README.md` (index, maps kit roles to existing docs), `docs/company/00-brief.md` (draft; owner must give the 3-month goal number and budget), `04-platform.md` (environments, secrets map by name, SLOs, watch layers, runbook), `09-reviews/2026-11-24.md` (baseline).
- **ADR 0012:** `main` deploys straight to production on purpose (Edit Mode saves; one Pages deployment). Protection = blocking gates + watch.
- **Production watch** `.github/workflows/scheduled-check.yml`: smoke every 30 min (pages, lang/dir, `build.txt` = tip of `main`, relay preflight), Lighthouse daily (perf ≥ 90, LCP ≤ 2.5 s, CLS ≤ 0.1), gitleaks full history + `npm audit` weekly. Read-only; opens one issue per failing check (`scripts/ops/alert-issue.sh`). Logic in `scripts/ops/checks.mjs`, 17 unit tests, never pins content.
- **PR gate:** `preview.yml` gains a `security` job (gitleaks on the PR, `npm audit` blocking on critical). Dependabot weekly grouped PRs; PR template with the AGENTS.md checks.
- **Findings:** 5 high advisories in build deps (fix available; Now item). `ADMIN_PREVIEW` and `CLOUDFLARE_API_TOKEN` are unset, so `admin-preview.yml` has skipped on every run. ARCHITECTURE / DEPLOYMENT / SECURITY docs still describe a WhatsApp-only form.
- **Baseline:** Lighthouse mobile he/ar/en 97/100/100, LCP 1.4/1.1/1.3 s. DORA 28 d: 4 deploys, ~4 min lead time, 0 % failure.

## Brand logo + cross-agent skills — 2026-11-23 (PR #33)

- `src/assets/brand/logo-full.jpg`: the owner's full logo (mark + Hebrew name + tagline, 1080×1080). Stored for reference; not yet used on the site (the header and share image use `clinic-mark.svg`).
- `.agents/skills/`: copies of the 12 project skills for non-Claude agents (Codex etc.). Identical to `.claude/skills/`; keep them in sync when a skill changes.

## Spec Kit + constitution — 2026-11-18 (merged, PR #32)

- Spec Kit 1.4.2 for Claude: `.specify/` and the `/speckit-*` skills in `.claude/skills/`. Workflow: constitution → specify → (clarify) → plan → tasks → implement.
- `.specify/memory/constitution.md` v1.0.0: simple code and small files (new files ≤400 lines, none over 800, an over-400 file must not grow), a test for every feature (expectations from data, never pinned content), mobile-first at 375px, `npm run dev` runs everything locally with no env or secrets. It defers to `AGENTS.md` for the legal rules.
- Existing debt against the file-size rule: `workers/admin/src/index.ts` (870 lines) plus nine files between 400 and 800 lines. Split them when next touched.

## Legal pages and privacy accuracy — 2026-11-08 (branch `legal/terms-cookies-privacy-accuracy`, not pushed)

- New `/[locale]/terms/` and `/[locale]/cookies/` (content in `src/data/site-policies.ts`), linked from the footer's Information column. Clinic details block (`BusinessDetails.astro`) on privacy, terms and cookies, read from `clinic.ts`.
- **Fixed a false privacy notice.** The form's inline notice still said nothing is sent to a server (WhatsApp-only), but the form POSTs to the live email relay (Cloudflare Worker → Resend → clinic inbox). The policy also claimed an encrypted database and 12-month deletion that never existed. Both now describe the real flow.
- No cookie banner on purpose: the site sets no cookies and runs no analytics; only the accessibility panel uses localStorage; Google Maps loads on click.
- No refund policy on purpose: nothing is sold online, and prices may not be advertised.
- **Open for owner/lawyer:** legal review of all three texts (he/ar native review too); retention period for enquiries; which mailbox `MAIL_TO` is; whether the license number must appear; **the 10 published before/after treatment-work photos** (see ADR 0010) — prohibited-advertising risk under the 2009 dentists' regulations.

## Apple design + Liquid Glass — 2026-11-08

- **Header** (`Header.astro`): no background bar. Clinic mark, a centred
  Liquid Glass capsule (Home · About · Treatments · FAQ) with a white lens
  that glides to the hovered/focused item, a glass language capsule, and one
  filled "Contact us" action. Phones: glass menu button + glass sheet. A
  scroll-edge blur fades content under the header instead of a solid strip.
- **Design language** (`global.css`, "APPLE DESIGN LANGUAGE"): `.glass`
  (functional layer only — header controls, menus, action bar, a11y button
  and panel; never cards), `.press`, `.btn-filled/.btn-tinted`, `.icon-tile`,
  `.card/.card-interactive`, `.brand-wash`. Capsule buttons, 22px cards,
  semibold display headings, iOS curve. Reduce-transparency / increase-
  contrast / the site's own contrast and stop-motion settings fall back to
  solid, static surfaces. Admin mirrored tokens updated (`tokens.ts`).
- **Bug fixed:** every `text-[var(--text-*)]` class compiled to a COLOUR, so
  the designed font sizes never applied (77 places). Use
  `text-[length:var(--text-*)]` for sizes.
- **Footer** (`Footer.astro`): dark "Stay in touch" band (Instagram), columns
  Treatments (all 8) · The clinic · Information · Contact (address), legal row
  with social icon tiles (Facebook / Google appear once their URLs are in
  `contact-facts.json`) and a smaller SKOVA credit. The phone stays out of the
  footer: one tap-to-call link on phones (the action bar).
- **WhatsApp icon** is now the official filled mark (one entry in `Icon.astro`).
- **SEO status (Search Console, Nov 2026):** 1 page indexed, 44 "crawled –
  not indexed". Remedies are owner facts: confirmed hours, one main phone,
  steady Google reviews, citations (easy, Dapei Zahav, doctors.co.il, Bing
  Places, Apple), doctor credentials, Facebook / GBP URLs.

## Studio credit — 2026-10-28

The footer's last line is the studio credit "Developed by ©SKOVA", linking to
https://skova.dev in a new tab (`src/components/sections/Footer.astro`). It is
English in every locale: isolated left-to-right with `.u-ltr`, `lang="en"`, and
set in the English face with a system fallback, because `--font-en` is only
defined on the English pages. The new-tab hint is screen-reader text inside the
link, so the accessible name contains the visible text. Verified: all gates,
axe clean in he/ar/en at 375 px and desktop, nothing covers it.

## Favicon — 2026-10-01 (PRs #16, #18, #19, #21; live 4513b42)

Google Search showed the Astro starter's "A" (`public/favicon.ico` was the
template icon). Now: every page declares exactly ONE icon,
`<link rel="icon" href="/favicon.ico">` — keep that URL stable. `/favicon.ico`
(16–192 px) is rendered at build from the clinic's vector logo,
`src/assets/brand/clinic-mark.svg` — the ONE logo source, which the schema
logo `/logo.png` also uses. (A screenshot of the logo was tried first and
replaced: it carried a near-white background that Google and dark tabs drew
as a white box.) `/apple-touch-icon.png` is served but not declared. No other
icon or manifest is published, and the SEO gate fails if a page declares
anything else or an alternative icon is served. Google requested to recrawl `/` and `/he/` on 2026-10-01 (both last
crawled 27 Sep); its result icon updates only after it reprocesses the home
page — do not change the favicon URL to "bust" its cache.

## Accessibility — 2026-10-07

Target: IS 5568 Part 1 (September 2023 edition) at level AA — WCAG 2.0 with
national changes (2.4.10 at AA; 3.1.2 not applicable). Basis checked against
the Commission's gov.il guide on accessibility statements (updated
15.04.2026) and the standard's PDF; notes in the header of `src/data/legal.ts`.

- **Site fixes:** keyboard focus is scrolled clear of the sticky header and the
  phone action bar (2.4.11); the doctor's-work strip is a `group`, not a
  second landmark with the section's name; the header switches to its compact
  menu (and may wrap) when text is enlarged, so nothing scrolls sideways.
- **Accessibility settings** (`AccessibilityControl.astro`,
  `src/lib/a11y-prefs.ts`): a round 44 px button, by default in the lower
  corner (above the phone action bar). It can be dragged to any height along
  the left or right edge, snaps to the nearer side, never covers the header
  or the action bar, and the position is remembered (Reset restores it). Native
  `<dialog>`: text 100/115/130 %, higher contrast, underlined links, stop
  animation, reset, statement link. Saved in localStorage only, applied
  before paint; with nothing chosen the site is pixel-identical to before
  apart from the button. Not an overlay and no screen-reader imitation.
- **Statement** `/he|ar|en/accessibility/`: standard and level, measures,
  how it was tested, known limitations (Google map is third-party content),
  physical arrangements, contact by the clinic phone; its own date
  (`ACCESSIBILITY_UPDATED`). Footer link "הצהרת נגישות / بيان إمكانية الوصول /
  Accessibility Statement" plus the panel link = the two required routes.
- **Tests:** `tests/e2e/accessibility.spec.ts` (Chromium and WebKit) and
  `tests/unit/a11y-prefs.test.ts`.

OWNER INFORMATION REQUIRED (the statement says these are not yet published
rather than guessing):
1. Physical accessibility of the clinic — parking (accessible bay?), route
   from the street, steps/ramp at the entrance, door width, treatment room,
   toilet, any aids. Then replace the "arrangements" section in
   `src/data/legal.ts` and set `PHYSICAL_ACCESSIBILITY_CONFIRMED`.
2. Whether the clinic employs 25 or more people (then a named accessibility
   coordinator and contact details are required in the statement).
3. Optionally an email for accessibility reports (`ACCESSIBILITY_CONTACT`).

## Link preview — 2026-10-07

Every page's share preview (WhatsApp, iMessage, Facebook, X) is the clinic
logo: `https://www.drkhalilkanani.com/social/clinic-share-v1.png`, 1200×630,
rendered at build from `src/assets/brand/clinic-mark.svg`
(`src/lib/social-image.ts`). It replaced an illustration of a tooth and a
dental mirror. To change the picture again, render it at a new version
(`-v2`), never new bytes behind the same URL — platforms cache by URL. The SEO
gate fails if a page's `og:image` is off-host, if `og:image:secure_url` or
`twitter:image` differ from it, or if the image is not a 1200×630 PNG.

## SEO + GEO project — 2026-10-01

Research: `docs/seo/SEO-GEO-BASELINE.md` (measured starting point),
`docs/seo/SEARCH-INTENT-MAP.md` (one page per query, HE/AR/EN evidence),
`docs/seo/LOCAL-CITATIONS.md`, `docs/seo/SEO-GEO-MONITORING.md` (what to re-measure,
monthly). First release PR #14: titles in searched words, generated treatments
description, related-treatment links, ProfilePage. The biggest remaining
levers are owner facts and listings, not code: one phone number, published
hours, the name form (a different Dr. Wasim Khalil Kanani shares the town and
AI answers already merge the two), Business Profile review clean-up, and
listings on easy.co.il / Dapei Zahav / doctors.co.il.

## Current state — 2026-09-30 (read this first; older sections below are history)

**CMS reliability pass — RELEASED 2026-09-30** (PR #10, merge 22cdefa; follow-up
PR #11, merge 35d2e6c). Rollback point: tag `rollback/pre-cms-reliability-2026-09-30`
(b0b1007). Production smoke test passed: every editor and both photo managers open
with their data; the latest-status endpoint reports live changes as published.
Merge → live measured at 7 min 00 s and 4 min 09 s; the variable part is
GitHub Pages' own deploy step (1–3 min). Every defect below was
reproduced on the real staging admin, fixed at its cause, given a regression
test, and re-tested on staging.

**Staging admin** — `admin-staging.drkhalilkanani.com`, Worker
`drkanani-admin-staging` (`wrangler.toml [env.staging]`). Same Access policy
and exact-email list as production; its own Access app (7-day session). It
writes ONLY to branch `cms/integration`, which never deploys the public site.
Workers Builds trigger "admin-staging (cms/integration)" rebuilds it on every
push to that branch. Test destructively there, never on `main`. To bring new
code to it: merge the feature branch into `cms/integration`. After testing,
reset its content to production's (`git checkout <prod> -- src/data` plus
removing test images), as done in 6956e43.

Defects found on staging and their causes:

| What the doctor saw | Cause | Fix |
|---|---|---|
| Second iPhone photo: "unexpected error" | 7.7 MB base64 per photo; the invisible-mark filter also scanned it → Worker `exceededResources` | filter skips image data; photos > 2560 px scaled in the browser; upload auto-retried; missing descriptions caught before upload |
| An edit committed but never published | an invisible RTL mark from the iPhone keyboard; the Worker accepted it, CI's mixed-script lint refused it | the Worker applies the same rule (`src/lib/text-hygiene.ts`): marks removed, look-alike letters refused at the field |
| Deploys failing on unrelated content | e2e tests pinned to live content | tests are content-independent; `scripts/check-content-independence.mjs` proves it |
| "Failed" forever after a flaky deploy | no retry; superseded commits reported as failed | `retry-deploy.yml` re-runs once; failed-but-live ⇒ published |
| Stale text overwrote another tab's change | "load latest" did not delete the rescued draft; drafts had no base version | discarding deletes it; drafts keep their base SHA ⇒ conflict, never overwrite |
| Page reloaded under an open editor | auto-reload decided 1.2 s early; relied on the dialog close event (not delivered to background tabs) | reloads only into the saving editor, re-checks, else waits for close |
| "Photo 5: no file chosen" | Save pressed while a big photo was still being prepared skipped confirmation and sent it without its file | Save waits ("Preparing the photos…") |
| Unclear validation | anonymous "retype the word"; four identical "Treatment steps" lines | issues name the field / step |

Measured on staging (2026-09-30): text saves commit in 1.9–3.0 s (median
2.4 s, n≈20); photo saves 4.5–13 s (two photos incl. a 4032 px one: 13 s).
Save → edit view updated: 47–54 s when the Cloudflare build queue is free,
~78 s when queued behind the previous build. One transient Cloudflare queue
of 14–17 min was observed (15:00 UTC); the editor then says "taking longer
than usual; still checking" and never claims failure or success.

Production deploy (`deploy.yml`) now runs verify ‖ build ‖ e2e (2 shards) in
parallel; all still block the deploy.

**Sign-in (2026-10-01): Google first, one-time code as backup.** On iPhone
Safari the Cloudflare one-time-code page kept showing "This One-Time Pin has
already been used" — outside our code, so the doctor's normal path no longer
uses it.

- Google Cloud project `dr-kanani-admin`: OAuth app published (basic scopes
  only — no verification needed), Web client "Cloudflare Access
  (admin.drkhalilkanani.com)", origin `https://late-queen-efb5.cloudflareaccess.com`,
  redirect `…/cdn-cgi/access/callback`. The client secret lives only in
  Cloudflare; it was pasted by the owner, never handled by an agent.
- Cloudflare Zero Trust login method "Google" (d7fda7c1…) next to One-time PIN
  on BOTH Access apps (admin and admin-staging). "Instant authentication" is
  off so the login page shows "Sign in with Google" with the code form below.
- Unchanged: the reusable exact-email policy (3 addresses, no "everyone"), the
  Worker's `ALLOWED_EMAILS` check, JWT + audience verification, 7-day app
  sessions (SameSite=Lax, HttpOnly, no binding cookie).
- Verified: Google sign-in on staging and production (session endpoint
  accepts it, refresh and /he /ar /en keep it); signed-out requests go to the
  login page; **physical iPhone Safari: Google sign-in, close and reopen —
  passed (owner, 2026-10-01).** An outside Google account was not tried live
  (no second account); it is refused by the policy and by the Worker list.
- If Google sign-in ever breaks (`deleted_client`, `invalid_client`): add a new
  secret to the Google client and paste it into the Cloudflare login method.

## Current state — 2026-09-27 (read this first; older sections below are history)

- **Edit Mode is released.** admin.drkhalilkanani.com commits to `main`; every
  save runs the full deploy workflow and reaches the public site in ~4 min.
  The editor says "Live ✓" only when the public `build.txt` has the commit.
- **Access:** Cloudflare Access policy "Doctor, developer and clinic staff"
  (3 exact emails, OTP) + the Worker's `ALLOWED_EMAILS` secret (same 3). Staff
  have full editing rights; there are no per-person roles.
- **Photo uploads have no minimum size** (PR #5, merged and live
  2026-09-27). 1080px Instagram exports were being refused.
- **SEO foundation** (PR #6, merged and live 2026-09-27): robots.txt, canonical
  sitemap, JSON-LD on the real origin (it named `example.invalid` before),
  og:image, localized titles with the town, logo, IndexNow on deploy, and a
  deploy-blocking SEO crawl (`npm run lint:seo`). See docs/seo/SEO-RUNBOOK.md,
  docs/seo/SEO-SEARCH-MAP.md, docs/seo/SEO-BASELINE.md, ADR 0011.
- **Search Console:** Domain property verified by a DNS TXT record on the
  Cloudflare zone (do not remove it); sitemap submitted and read. Google
  Business Profile "ד״ר חליל כנעאני" is verified; public visibility not yet
  observed. The JSON-LD clinic name equals the profile name.
- **Owner actions outstanding:** Bing Webmaster Tools, opening hours (site and
  profile), completing the Business Profile, confirmed Arabic and Latin
  spellings of the doctor's name, the clinic's Facebook URL and the profile's
  share link (enter both in Edit Mode → contact; they flow into `sameAs`).

## Status (as of 2026-09-24)

**LIVE** at https://www.drkhalilkanani.com (GitHub Pages, deploys on push to
`main`).

Phase 3 is merged into `main` through
[PR #1](https://github.com/saeedkhoury/dr-khalil-kanani-web/pull/1), following the
owner's explicit merge/deploy instruction on 2026-09-21. Merge `ea6f49e` deployed
successfully in [production run 35603231942](https://github.com/saeedkhoury/dr-khalil-kanani-web/actions/runs/35603231942).
The production workflow runs on push; its latest successful run is the
deployment source of truth. The implementation passed 76 unit tests, 19
Chromium/axe tests and the 41-page HTML audit locally and in production CI.
A live desktop form check then exposed blur validation moving the consent
checkbox during a click. Inline error space is now reserved, with three new
locale regression tests bringing the browser suite to 22. Owner verification and manual checks below
remain outstanding; merge authorization did not change fact verification.

Location/design follow-up on 2026-09-21: the owner supplied Street 1003 and
`https://waze.com/ul/hsvbgrg6s4`. Its resolved destination is
`32.9336,35.148804`; only street and coordinates were changed to owner-supplied.
Google Maps, the original Waze link and the opt-in map panel now render in all
three locales. The location section is a unified directions/map layout; the
narrow fact strip at the bottom of the hero was removed as requested.
Three destination/embed tests brought the browser suite to 25.
The real Google iframe was also loaded in Chromium and its rendered map/marker
visually checked. This confirms rendering, not an on-site arrival check.

The gallery now shows three real treatment-work photographs, individually
opened and matched to posts on the clinic's Instagram. The owner explicitly
requested these after the prior exclusion was explained; the scoped direction
and source URLs are recorded in [ADR 0009](docs/decisions/0009-owner-directed-instagram-gallery.md).
Each original is shown uncropped, with localized descriptive text, a full-size
viewer. Per-photo links were removed at the owner’s request; one profile-button
row sits above the gallery. Instagram is configured; Facebook stays hidden
until the owner supplies its URL. Original post URLs remain in the manifest
for internal provenance. These replace the AI illustrations in the
visible gallery; the original illustration assets remain available as fallback.
Patient consent and legal clearance have not been independently verified.

The original vector tooth mark sits at the top-left of the desktop hero and centered on mobile in
all locales, with layered 3D depth and hero-scoped mouse tracking. Touch,
reduced-motion and no-JS visitors receive the static mark. The empty portrait
panel remains removed from the homepage and About pages; no actual doctor
portrait has been supplied. Other supplied treatment images remain outside
the published manifest in `.private-assets/reviewed-2026-09-21-upload/`.
The original aligner illustration was restored after preserving the patient
image that had replaced it locally.

The separate Cloudflare `Workers Builds: dr-khalil-kanani-web` failure was
investigated after account sign-in. Its build had no environment variables, so
the launch gate correctly refused the three unconfirmed published fields.
That unused Worker had both public/preview URLs disabled and no custom domain
or route. With explicit owner approval, its Git connection was disconnected on
2026-09-21; the dashboard now offers **Connect**. Future pushes use the gated
GitHub Pages workflow. Historical failed checks remain historical; the Worker
was not deleted, and DNS and clinic verification were not changed.

### Closed (not actioned): Git-history remediation — see `docs/legal-security/GIT-HISTORY-REMEDIATION.md`

Thirteen patient before/after photographs were committed to this **public**
repository on 2026-09-21 in `7cd7ea5`. They were removed from the tree in
`e822ce7` but **remain in public Git history**. They were not referenced by the site at that time. The later owner-directed
gallery publishes only the three reviewed originals listed in ADR 0009; it
does not resolve the historical exposure of the remaining files.

**Closed by the owner, not actioned** (recorded 2026-11-24, PR #2's text):
the images are deliberately published on the site, so rewriting history
protects nothing. The repository stays public (owner decision 2026-11-24;
GitHub Pages needs a paid plan for private repos). Whether publishing patient
imagery is lawful remains open for counsel. Reasoning in
[docs/legal-security/GIT-HISTORY-REMEDIATION.md](docs/legal-security/GIT-HISTORY-REMEDIATION.md).

### Branch `feat/admin-cms` — local audit complete, unmerged

**LOCAL CODE AUDIT: PASS for local code and reproducible builds.**
The seven supplied CMS findings are resolved and
re-proved. Two additional findings were separately recorded and fixed:
publication status accepted unrelated workflow success, and hours could
silently overwrite a newer revision. Full recovery evidence, commit list,
before/fix/test/after results and the reconstructed 61-row requirement matrix
are in [the remediation audit](docs/audits/2026-09-24-admin-cms-remediation.md).
Post-audit image hardening in `2e1087e` also rejects incomplete PNG/JPEG
structure before committing an upload. The Worker validates framing and PNG
CRCs; it does not decode compressed pixels. GitHub token documentation now
requires `Contents: Read and write` plus `Actions: Read` for authenticated
deployment status, still pending real-token verification.

Commit `3943e50` vendors the exact four Noto WOFF2 payloads from the accepted
public baseline and uses Astro's local font provider. [Font provenance and
licenses](docs/engineering/FONTS.md) records the upstream CDN responses, byte hashes,
and bundled SIL OFL 1.1 licenses. A cache-cleared production build passed
with outbound network denied except localhost, which Astro needs internally.

The original 61-row matrix was not supplied; the current reconstructed matrix
has **54 PASS / 0 FAIL / 7 BLOCKED**. R54 now passes because two independent
clean installs produced identical 128-file output trees. The CMS
image-validation defect is corrected. The matrix does not
claim original row identities.
Production/integration rows remain blocked, with no real infrastructure test.

The CMS manages only opening hours and clinic photography. Published clinic
photographs now render on the existing About page in all three locales;
unpublished photos and empty collections produce no section. Treatment work
remains developer-managed on the homepage. English is still seeded from Arabic
with `needsEnglishReview: true` until a developer supplies reviewed English.

CMS text uses the same claims rules in the Worker and CLI. Upload allocation
checks repository files as well as the manifest, so orphan files are skipped.
Hours saves require the form's loaded blob SHA and never retry a conflict.
Publication is tied to the exact SHA and production deployment workflow.

**Nothing was pushed, merged, deployed or configured in this workstream.**
Access settings, the identity list, GitHub token, content branch, WAF and domain
still require approved configuration. Test GitHub requests use mocks only.
No real credential was used and `.agents/` remains untracked.

Verification from a clean detached worktree with a fresh lockfile install:

- `npm run verify`: all gates pass; Astro reports zero diagnostics.
- Unit suite: **422 passed**, including **260 admin Worker** and **37 appointment
  Worker** tests, also run separately.
- Playwright: **52 passed**; tested axe states have zero violations.
- Production build with the existing exact three-field acknowledgement passes;
  built-HTML accessibility audit passes **47 pages**.
- Independent clean builds A and B: **128 files each, zero differences**, same
  SHA-256 tree digest (`5a2ebe4065e878b6e8f3953fab969bc2f23d8ded60598bca8cf7ef620c395ab6`).
  Against the unchanged accepted baseline, the local-provider migration has
  four generated font paths added, four removed, and 47 HTML font-markup
  changes. The four font payloads are byte-identical to the baseline; stripping
  only font markup leaves all 47 HTML files identical. The earlier
  all-unpublished fixture was byte-identical before this migration.
- Homepage and About screenshots at 375px and 1440px in he/ar/en are
  pixel-identical to the accepted baseline; the Noto faces load and directions
  remain correct.
- Six populated clinic-gallery screenshots were opened: he/ar/en at 375/1440.
- Access guard mutations fail their tests; current-tree credential-pattern
  scan found no matches. Existing public media history is unchanged.

The empty current photography manifest and placeholder hours remain unchanged.
No clinic fact has been promoted to verified. Real-device/native-language/legal
checks below remain outstanding.

### Known: the public stylesheet includes unused documentation utilities

Four utilities from docs/.claude prose predate the CMS. They were deliberately
left unchanged under the owner's scope restriction. Worker and test sources
remain excluded from public Tailwind scanning.

### Branch `codex/visual-cms` — Visual CMS, local implementation complete

`admin.drkhalilkanani.com` is now **the website with Edit Mode on**, not a
dashboard. Same Astro components, same 47 pages; a pencil appears beside each
editable section. See [docs/engineering/VISUAL-CMS.md](docs/engineering/VISUAL-CMS.md).

This supersedes the earlier "hours and gallery only" design and ADR 0004's
"no CMS" position.

Editable: site copy, doctor profile, treatments (add/edit/reorder/publish/
delete), FAQ (same), opening hours, contact facts, clinic photography
(upload, multi-upload, replace, publish/unpublish, delete, drag to reorder).

`treatmentWork` remains developer-managed and structurally unwritable by the
Worker. Legal, privacy, accessibility and security copy likewise.

**Proven mechanically:** `npm run verify:same-site` strips the editor chrome
from all 47 admin pages and requires what remains to equal the public page
exactly — 47/47. The public build carries no editor string or asset.

**Public output:** 128 files, 47 pages. The only change from the frozen
audited HEAD is `/`, which now renders the same composition as `/he/` with its
canonical still pointing there.

**Integration (2026-09-24/25).** The Access application (One-time PIN only,
two exact addresses, 24h, HttpOnly cookie), custom domain, Worker secrets and
the `/api/` rate limit exist. The Worker is deployed from
`codex/visual-cms-integration`, which is its only write target and has no
public deploy workflow. `workers.dev` and preview URLs return 404.

**Real-user fixes.** The owner found photo replacement and treatment editing
broken by hand while every test passed. Using the deployed admin found why:
photos over 1 MB (every phone photo) could not be replaced or deleted and
thumbnails were corrupted (GitHub sends no inline content over 1 MB; the Worker
read images as text); "Edit treatment" rendered the first treatment 1,700px
below the fold; a second save conflicted; errors were raw codes and were
overwritten within seconds by a status poller. All fixed and retested live —
see `tests/e2e/cms-journeys.spec.ts`, whose fixture GitHub behaves like the
real one. CMS commits say `Changed by: CMS admin`, never an address.

**Automatic refresh (2026-09-25).** Cloudflare Workers Builds rebuilds the
admin Worker on every push to `codex/visual-cms-integration` (one trigger, that
branch only, preview builds off): `npm run build:admin:ci` runs the data and
claims gates, builds, and writes the commit into `build.txt`; the Worker
reports `preview: ready` only when the SERVED build contains the saved commit,
and the editor then reloads itself. The build token was created by Cloudflare's
own connect flow and narrowed to Workers Scripts (edit), Workers Routes (edit,
drkhalilkanani.com only), Account Settings, Memberships and User Details (read);
no Cloudflare credential exists in GitHub. The editor interface is localised
(HE/AR RTL, EN LTR). `.github/workflows/admin-preview.yml` is an unused
alternative, off unless `ADMIN_PREVIEW=on`.

**Photo manager (2026-09-25).** The clinic gallery's Edit control now ends
the section's title row (far left in HE/AR, right in EN); the end-of-gallery
tile is gone. It opens a photo-first manager (full screen on a phone, a large
sheet on a desktop): every photo has a delete ✕ and an edit ✎ in its corners;
long-press (touch) or click-and-hold (mouse) and drag reorders, a quick swipe
still scrolls, Escape cancels, and Move earlier/later buttons appear on
keyboard focus. The ✎ editor frames the photo (drag to position, zoom 1–3,
phone-size preview), replaces it, edits HE/AR/EN descriptions and shows or
hides it. Framing is stored as `frame {x, y, zoom}` — three numbers validated
by the schema, never CSS — and the public clinic gallery renders every photo
in one 4:3 frame with `object-fit: cover`, so desktop and phone match.
A published photo is never deleted in one step: ✕ offers to hide it first.
New and replacement photos stay in the browser until Save; only then, with the
no-patient confirmation ticked, are they uploaded (`/api/photos/stage` refuses
without it) and the whole gallery is written as ONE commit through the Git
Data API, fast-forward only (a concurrent change is a conflict, never
overwritten). Status is truthful: test mode says "Updated in the test view"
only when the served admin build contains the commit; production says "Live"
only when `https://www.drkhalilkanani.com/build.txt` is that commit or a
descendant. The old per-action photo endpoints remain but the editor no
longer uses them.

**Doctor's work in the CMS (2026-09-25, ADR 0010).** At the owner's
direction the doctor's work ("עבודות הרופא") is now managed in Edit Mode as its
own gallery, separate from clinic photography. The twelve records moved
losslessly to `src/data/treatment-work.json` (public build byte-identical
before and after). Each gallery ends with its own Edit tile — the work strip
opens "Manage the doctor's work", the clinic grid opens "Manage clinic photos"
— and both use one manager: per-card show/hide, replace and a drag handle,
corner edit and delete, long-press or handle drag, keyboard Move buttons,
Cancel/Save in a footer. The Worker maps the two names to their fixed files;
the browser never sends a path. Doctor's-work uploads need the owner's
approval (recorded in the commit); the plain before/after descriptor is
allowed in that file's text and every other claims rule still applies. Tests
no longer borrow a patient image or pin today's content. Legal review of
publishing such images remains open (ADR 0009/0010).

**Still open:** release to `main` awaits owner approval. At release, the
Workers Builds trigger's branch and the Worker's `CONTENT_BRANCH` move to
`main` together, and the integration branch is retired. `deploy.yml` now
writes `build.txt` (needed for the "Live" claim); it runs only on `main`, so
it too takes effect only at release.

## What exists

- Astro 7.3 + Tailwind 4.3, fully static, no adapter, no server
- Three locales (he / ar / en), full RTL, 47 built pages
- 6 treatments × 3 locales, authored to the medical-claims discipline
- Appointment requests use the separate email-relay Worker; quick phone and WhatsApp contact remain available
- Picture gallery, editorial grid + `<dialog>` lightbox, data-driven from
  `src/data/media.ts`; three owner-selected Instagram treatment posts and source links
- Original tooth logo with layered 3D depth and optional mouse tracking
- Google review aggregate + link-out, renders nothing until figures are supplied
- Click-to-load map facade (ADR 0008), renders nothing without a confirmed pin
- Accessibility statement and privacy policy (drafts, need legal review)

The site uses the light palette, including native controls when the OS prefers
dark mode. An early `color-scheme: only light` meta declaration explicitly opts
out of browser auto-darkening before CSS loads, backed by the same CSS policy.
An app-level forced recoloring mode can still override site rendering; the
owner’s iPhone screenshots show inverted photographs and require checking the
app’s Auto Dark mode, not just emulating the OS preference. The homepage closing contact banner, repeated hero phone
line, map phone blocks and footer contact/hours columns were removed. The
contact page retains full details; desktop header and mobile action bar retain
quick contact. The browser suite now contains 34 tests.

### Enforcement gates

| Gate | Command | Blocks |
|---|---|---|
| Launch gate (published vs hidden) | `npm run build` | production build |
| Claims linter | `npm run lint:claims` | verify + CI |
| Mixed-script (homoglyph) linter | `npm run lint:scripts` | verify + CI |
| Asset guard (unregistered media) | `npm run lint:assets` | **pre-commit** + CI |
| Accessibility audit of built HTML | `npm run lint:a11y` | preview + deploy |
| Unit tests (422) | `npm test` | CI |
| Type/template check | `npm run check` | verify + CI |
| Chromium + axe browser QA (52 tests) | `npm run test:e2e` | preview + deploy |

`VERIFY_RELAX=1` is **preview only**. Production uses `ACK_UNVERIFIED`, an
explicit per-field allowlist; anything not on it fails the build.

## Verified — 2026-09-21 follow-up

| Check | Result |
|---|---|
| Unit tests | 76 pass, 0 fail |
| `npm run verify` | Pass, zero type errors/warnings/hints |
| Production build | 41 pages with existing CI `ASTRO_SITE` and exact three-field `ACK_UNVERIFIED`; no `VERIFY_RELAX` |
| Bare `npm run build` | Correctly refuses the three unconfirmed published fields |
| Heading order (2.4.10, AA-mandatory in Israel) | 41/41 pages, no skips, 1×`h1` |
| Duplicate ids / missing alt / unnamed controls / `lang`+`dir` | 41/41 pages clean |
| Browser matrix | 39 localized pages × 375/768/1440px; no overflow, browser errors, failing responses or third-party requests |
| axe | Zero WCAG 2/2.1 A/AA violations across matrix, root/404, populated fixtures and open lightbox |
| Contact flow | Empty/invalid/missing-consent states; intercepted WhatsApp handoff and blocked-popup fallback in he/ar/en |
| Motion | Normal/reduced-motion, no JS, and failed observer initialization checked |
| Populated Phase 3 components | Gallery opens/navigates/closes/restores focus; Arabic Western digits; map loads only after press (request intercepted) |
| Visual review | Homepage/contact screenshots sampled at top, middle and footer in all three locales × three widths; synthetic lightbox inspected |
| Instagram gallery follow-up | Three matched originals load; uncropped tiles and profile buttons checked in he/ar/en at 375/768/1440px; mobile lightboxes visually inspected; gallery axe and navigation pass |
| Picture/logo follow-up | Hero screenshots inspected in all locales at 375/768/1440px; loaded gallery and lightbox checked; desktop pointer tracking/reset, reduced-motion and emulated coarse-pointer fallback pass |

Browser fixtures build in an OS temporary copy using the existing vector mark
and synthetic rating/coordinates. They never modify `src/data/` or production
`dist/`, and are removed when testing finishes.

QA fixes: gallery JSON now precedes its script and escapes `<`; tablet
navigation collapses before overflow; WhatsApp opens one tab without redirecting
the original; Arabic ratings use Western digits; Hebrew h3 tracking is neutral;
mobile footer clearance includes safe-area insets; reveal hiding starts after
observers and the failsafe exist. The asset guard scans tracked files in CI,
reads staged registrations, fails on Git errors and disallows CI bypass.

## NOT verified

VoiceOver, physical iPhone/Android app handoff, outdoor legibility, native
language review, on-site arrival at the supplied pin and live rating confirmation remain unperformed.
Screenshot review is not a screen-reader or real-device pass. No approved
visual regression baseline exists. See [docs/engineering/QA-CHECKLIST.md](docs/engineering/QA-CHECKLIST.md)
for the remaining human checks.

## Outstanding owner verification

Five facts remain unverified. The bare production build blocks the three
published fields; CI already explicitly acknowledges those three. The two
hidden/overridden fields warn. The street and map pin were supplied by the
owner on 2026-09-21 and are now marked `owner`.

| Field | Needs |
|---|---|
| `hours` | Opening hours, Sun–Thu / Fri / Sat — now edited in `src/data/hours.json` |
| `siteUrl` | Confirmed domain (CI overrides it, so it never ships) |
| `doctor.ar` / `doctor.en` | Canonical Arabic spelling and Latin transliteration |
| `tagline.ar` | Native Arabic review |

Also blocking, but not build-enforced:

- **Israeli legal review** of the advertising-claims posture, the accessibility
  statement and the privacy policy.
- `doctor.credentials` is empty — no verifiable qualifications were found in any
  public source. Nothing may be written there without owner confirmation.
- `ACCESSIBILITY_CONTACT` in `src/data/legal.ts` needs a real name/phone/email.
- **Google Business Profile URL** (`clinic.social.googleBusiness`) and, once it
  exists, `clinic.googleRating` copied from the live profile. Reviews live on
  Google by legal necessity (ADR 0005); this is the clinic's only review surface.
- **Clinic photography** — 9–12 images (exterior, reception, rooms, equipment)
  plus a doctor portrait and one hero landscape. See `docs/design/ASSETS.md`.
  These are still distinct from the three treatment posts selected under ADR 0009.

## Known gaps (not blockers)

- 4 Tier-2 treatments unwritten: crowns, fillings, extractions, cleaning.
- The logo wordmark is Hebrew-only; no Arabic or English lockup exists. The UI
  works around this with the mark plus localised HTML text.
- Actual clinic and doctor photography is still pending. The hero uses the
  original mark and the picture gallery uses the three selected Instagram posts.

## Recommended next action

1. ~~Git-history remediation~~: closed by the owner, not actioned (2026-11-24).
2. Use the latest `Deploy to Production` run for deployment status. The obsolete
   Cloudflare Git connection has been disconnected with owner approval.
3. Complete the remaining human checks in `docs/engineering/QA-CHECKLIST.md`.
4. Send the owner the verification list above. Everything else waits on it.
