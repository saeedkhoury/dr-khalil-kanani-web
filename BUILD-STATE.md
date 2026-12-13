# Dr. Khalil Kanani — dental clinic website

- Project type(s): Web (static content site, Astro on GitHub Pages) + System (Cloudflare Workers: Edit Mode admin, appointment email relay)
- Track: Existing project (Client site shape: no payments, no go-to-market beyond SEO and local listings)
- Stage: 9 Operate & Grow, with stage 5 Engineering for each backlog item
- Next step: owner approves `docs/company/00-brief.md` and answers its two open items (3-month goal number, budget)
- Last updated: 2026-12-13
- Model policy: auto routing (haiku / sonnet / opus) · Fable: off
- Main-session model: sonnet (opus for architecture, security and legal-risk work)
- Spec mode: spec-kit for large features (`.specify/`, constitution v1.0.0); native for small ones

Read first: `AGENTS.md` (rules) → `HANDOFF.md` (state) → this file → `docs/README.md` (index).

## Gates
| # | Department | Status | Date | Artifact |
|---|---|---|---|---|
| K | Kickoff | **pending owner approval** (2 open items) | 2026-11-24 | docs/company/00-brief.md |
| 0 | Founder Office | skipped: client site, the clinic is the business | — | — |
| 1 | Product | PRD written | 2026-11-24 | docs/product/PRD.md, planning/ROADMAP.md |
| 2 | Engineering Leadership | recorded; docs drift noted | 2026-09 → 11 | docs/engineering/ARCHITECTURE.md, docs/decisions/ (0001–0012) |
| 3 | Design | recorded | 2026-11-08 | docs/design/DESIGN_SYSTEM.md (Apple design, PR #29) |
| 4 | Platform / DevOps | **in progress** (this PR) | 2026-11-24 | docs/company/04-platform.md |
| 5 | Engineering | ongoing | | backlog below |
| 6 | QA & Security | partly: automated gates green; human checks open | | docs/engineering/QA-CHECKLIST.md |
| 7 | Release | release = merge to `main` (ADR 0012) | | deploy log below, CHANGELOG.md |
| 8 | Go-to-Market | SEO and local listings only | 2026-10-01 | docs/SEO-*.md, docs/seo/LOCAL-CITATIONS.md |
| 9 | Operate & Grow | baseline review done | 2026-11-24 | docs/company/09-reviews/2026-11-24.md |

## Decisions
- 2026-11-25: the perf budget is judged on the median of 3 Lighthouse runs per page, after a warm-up request (PR #48).
- 2026-11-24: repository stays **public**: GitHub Pages needs a paid plan for private repos, and free secret scanning/push protection would be lost (owner).
- 2026-11-24: Git-history remediation closed, not actioned: the photos are published on purpose (owner; PR #41).
- 2026-11-24: `doctor.en` "Dr. Khalil Kanani" owner-confirmed; leaves `ACK_UNVERIFIED` (PR #42).
- 2026-11-24: TypeScript 7 skipped until `@astrojs/check` supports it (Dependabot #38 closed).
- 2026-11-24: `main` deploys straight to production; protection is the blocking gates plus a 30-min read-only watch, not a staging hop (the doctor's Edit Mode saves go to `main`; GitHub Pages hosts one deployment). ADR 0012.
- 2026-11-24: alerts are GitHub issues opened by `scheduled-check.yml` (no paging service; solo owner).
- 2026-11-24: PR dependency audit blocks on high (raised from critical after the upgrade cleared all advisories).
- 2026-11-22: Spec Kit + constitution v1.0.0 adopted (PR #32).

## Backlog
### Now
### Next
- [ ] Fix docs drift: `engineering/DEPLOYMENT.md` and `legal-security/SECURITY.md` still describe a WhatsApp-only form and Supabase; the live form uses the Resend relay (ARCHITECTURE fixed 2026-11-24)
- [ ] Owner: set `CLOUDFLARE_API_TOKEN` + `ADMIN_PREVIEW=on` so Edit Mode rebuilds itself after saves (level C: owner creates the token)
- [ ] Owner: enable Dependabot security updates (Settings → Code security)
- [ ] Split `workers/admin/src/index.ts` (870 lines) when next touched (constitution I)
- [ ] Tier-2 treatments: crowns, fillings, extractions, cleaning (planning/ROADMAP.md)
- [ ] Bump `lighthouse@12.2.1` in `scheduled-check.yml`: its LCP-element audit crashes on the runner's Chrome, so perf alerts cannot name the slow element
- [ ] If `/ar/` LCP drifts toward 2.5 s: subset the 162 KB Arabic font (hash-pinned in `docs/engineering/FONTS.md`; check Edit Mode text still renders)
### Later
- Optional external uptime monitor (UptimeRobot / Better Stack free tier), owner-created
- Clinic and doctor photography; ar/en logo lockups
- Educational content under the reg. 4 exemption (strongest permitted SEO play)
### Done
- [x] Dependabot minor/patch group, 6 updates (PR #52, 2026-12-13)
- [x] Performance budget restored: gallery photos lazy-load; alert #46 closed (PR #50, 2026-11-25)
- [x] Professional root README (PR #49, 2026-11-25)
- [x] Perf watch judges the median of 3 Lighthouse runs (PR #48, 2026-11-25)
- [x] gitleaks `ACCESS_AUD` false positives recorded by fingerprint (PR #47, 2026-11-24)
- [x] Confirmed-only doctor-name spellings on the clinic, doctor and WebSite nodes (PRs #42, #44, 2026-11-24)
- [x] Accessible names include the visible text, WCAG 2.5.3 (PR #40, 2026-11-24)
- [x] Dependency upgrade: 5 high + 2 moderate advisories → 0 (Dependabot #36's updates, rebuilt on main as this PR); PR audit gate raised to high (2026-11-24)
- [x] Docs organised by type; PRD written (`docs/product/PRD.md`) (2026-11-24)
- [x] Company kit + read-only production watch (PR #34, 2026-11-24)
- [x] Brand logo + `.agents/skills` (PR #33, 2026-11-24)
- [x] Spec Kit + constitution (PR #32, 2026-11-22)
- [x] Legal pages and accurate privacy notice (PR #30, 2026-11-08)
- [x] Apple design language, Liquid Glass header, new footer (PR #29, 2026-11-08)

## Services
| Service | Status | Environments |
|---|---|---|
| GitHub repo (public) | live; secret scanning + push protection on | — |
| Hosting: GitHub Pages | live | production only (ADR 0012) |
| Cloudflare Workers + Access | live | admin, admin-staging, relay |
| Resend (email) | live | production |
| Payments | N/A: nothing is sold online | — |
| Error tracking (Sentry) | N/A: static site | — |
| Analytics | N/A by decision: no cookies, no tracking | — |

Full list with reasons: `docs/company/04-platform.md` → Services.

## Metrics (latest review: 2026-11-24 · updated 2026-12-13)
| Metric | Target | 2026-11-24 | 2026-12-13 |
|---|---|---|---|
| North Star: **OPEN** (owner picks: enquiries, GSC clicks, or GBP calls) | — | — | — |
| Smoke checks passing (SLO) | 99.5 % / 28 d | starts after merge | not yet computed (watch runs green since 2026-11-26) |
| Mobile Lighthouse perf he / ar / en | ≥ 90 | 97 / 100 / 100 | 100 / 99 / 100 (median of 3, 2026-12-12) |
| LCP he / ar / en | ≤ 2.5 s | 1.4 / 1.1 / 1.3 s | 1.4 / 2.0 / 1.4 s |
| Perf budget days met (SLO 95 %) | 95 % | — | breached 2026-11-24 and 25, met daily since 2026-11-26 |
| High advisories (prod deps) | 0 | 0 | 0 |

## Approvals log (level B)
| Date | Action | Scope | User's words |
|---|---|---|---|
| 2026-11-22 | Merge PR #32 | merge commit 56e2380 | "merge #32 and pull" |
| 2026-11-23 | Delete remote branch `feat/og-logo-speckit` | tip 38de451 | "delete the old remote branch" |
| 2026-11-24 | Merge PR #34, then PR #33 | merge ba227e2 (#34); #33 after conflict resolution | "merge #34 and #33 and pull" |
| 2026-11-24 | Merge PR #39 | merge dbeac96 | "merge #39 and pull" |
| 2026-11-24 | Merge PR #40 when green; close Dependabot #38 | merge 38c8871 | "yes close #38 and merge #40 when green" |
| 2026-11-24 | Merge PR #35, #41, #42 | merges d309c30, 2cb29e3, 415b675 | "merge everything when green and pull" |
| 2026-11-24 | Merge PR #37 | merge de51fb0 | "merge #36 and #37 and pull" |
| 2026-11-24 | Merge PR #43 when green (rebuilt from Dependabot #36) | merge 3b0b36f | "merge it when green" |
| 2026-11-24 | Merge PR #44 when green | merge 80b81f1 | "yes fix it and merge when green" |
| 2026-11-24 | Merge PR #47 | merge fc827c4 | "merge #47" |
| 2026-11-25 | Merge PR #48 and #49 when green | merges ca764b1, 1572b62 | "merge #48 and #49 when green and pull" |
| 2026-11-25 | Open and merge PR #50 when green | merge 1e0d280 | "open the PR and merge when green" |
| 2026-12-13 | Merge PR #52 | merge 085c13c | "merge #52 and pull" |

## Release candidate (stage 7)
Not used: release = merge to `main` (ADR 0012). Each merge is one deploy-log row.

## Operations
- Recovery objectives: no server state (RPO n/a) · restore the public site < 1 h (revert + deploy) · Incident owner: repo owner · Alert route: GitHub issue → owner's GitHub email
- Backups: git (every clone is a full copy) · Last restore test: n/a (revert path exercised by normal deploys)
- Secret scanner: GitHub secret scanning + push protection; gitleaks per PR + weekly full history · Last scan: first gitleaks run = this PR's CI

## Reliability and delivery
- SLOs: site up and correct 99.5 % · edits live within 45 min 98 % · mobile perf budget 95 % of days (`docs/company/04-platform.md`)
- Infrastructure approach: platform-managed (GitHub Pages, Cloudflare); settings documented in 04-platform.md
- Watch layers: uptime monitor N/A (optional, owner) · scheduled CI check `scheduled-check.yml` · AI watch routine not set up
- Paging: N/A, solo owner; alerts are issues

## Deploy log (for DORA)
| ID | Version | Platform | SHA | Included PRs (merged at) | Exposed to production | Class | Outcome |
|---|---|---|---|---|---|---|---|
| D-001 | — | web | 8af9be4 | #28 (2026-10-28 11:20 UTC) | 2026-10-28 11:24 | minor | healthy |
| D-002 | — | web | b147a80 | #29 (2026-11-08 10:51) | 2026-11-08 10:56 | minor | healthy |
| D-003 | — | web | c782ee1 | #30 (2026-11-08 14:34) | 2026-11-08 14:39 | minor | healthy |
| D-004 | — | web | 56e2380 | #32 (2026-11-22 10:25) | 2026-11-22 10:29 | patch | healthy |
| D-005 | — | web | ba227e2 | #34 (2026-11-24 12:48) | 2026-11-24 12:52 | minor | healthy |
| D-006 | — | web | 14762a2 | #33 (2026-11-24 12:54) | 2026-11-24 12:58 | patch | healthy |
| D-007 | — | web | d309c30 | #35 (2026-11-24 12:59) | 2026-11-24 13:04 | patch | healthy |
| D-008 | — | web | dbeac96 | #39 (2026-11-24 13:09) | 2026-11-24 13:13 | patch | healthy |
| D-009 | — | web | 38c8871 | #40 (2026-11-24 13:12) | 2026-11-24 13:17 | patch | healthy |
| D-010 | — | web | 2cb29e3 | #41 (2026-11-24 13:37) | 2026-11-24 13:41 | patch | healthy |
| D-011 | — | web | de51fb0 | #37 (2026-11-24 13:39) | 2026-11-24 13:46 | minor | healthy |
| D-012 | — | web | 3b0b36f | #43 (2026-11-24 13:49) | 2026-11-24 13:53 | minor | healthy |
| D-013 | — | web | 415b675 | #42 (2026-11-24 13:50) | 2026-11-24 13:58 | patch | healthy |
| D-014 | — | web | 80b81f1 | #44 (2026-11-24 13:58) | 2026-11-24 14:02 | patch | healthy |
| D-015 | — | web | fc827c4 | #47 (2026-11-24 15:11) | 2026-11-24 15:15 | patch | healthy |
| D-016 | — | web | ca764b1 | #48 (2026-11-25 15:52) | not exposed: Pages API 500 at deploy step; shipped by D-018 | patch | deploy failed (platform) |
| D-017 | — | web | 1572b62 | #49 (2026-11-25 15:57) | not exposed: Pages API 500 at deploy step; shipped by D-018 | patch | deploy failed (platform) |
| D-018 | — | web | 1e0d280 | #50 (2026-11-25 16:16) | 2026-11-25 16:21 | patch | healthy; closed INC-001 |
| D-019 | — | web | 085c13c | #52 (2026-12-13 11:04) | 2026-12-13 11:08 | patch | healthy |

## Incident log
| ID | SEV | Started | Recovered | Caused by deployment | Cause | Review |
|---|---|---|---|---|---|---|
| INC-001 | SEV-4 (budget, no outage) | 2026-11-24 (first perf watch run) | 2026-11-25 16:21 (D-018); budget met daily from 2026-11-26 | no: latent since eaffc44 (2026-09-21), first measured by the new watch | work-gallery photos (257 KB) loaded eagerly below the fold; `/ar/` also carries a 162 KB font. LCP he / ar / en 2.7 / 3.3 / 2.4 s | issue #46; HANDOFF 2026-11-25 entry (first diagnosis "cold-CDN noise" was wrong) |

## Model log
| Stage | Main work done by | Notes |
|---|---|---|
| K + 4 + 9 baseline | opus (main session) | company kit, DevOps watch, baseline review |

## Risks and blockers
- 10 published treatment-work photos: prohibited-advertising risk pending legal review (owner + lawyer; ADR 0010)
- Shipped unverified fields `doctor.ar`, `tagline.ar` (owner to confirm; `deploy.yml` ACK list)
- Edit Mode does not auto-rebuild: `ADMIN_PREVIEW` / `CLOUDFLARE_API_TOKEN` unset (owner, level C)
- Scheduled workflows stop after 60 days without a commit on a public repo (weekly review checks the last run)
