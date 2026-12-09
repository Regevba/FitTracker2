# Future Work — Unified RICE Priority (2026-10-27)

> **🧊 PAUSED — project frozen 2026-12-08.** Nothing below is scheduled. See [`../setup/project-freeze-2026-12-08.md`](../setup/project-freeze-2026-12-08.md) for the freeze record and restart guide; re-verify every item against the repo before resuming.

> **Status:** CURRENT · the single prioritized list of **all open work** across every layer
> (iOS product, framework, test, web/fitme-story, ops/cadence, operator actions, research).
> Supersedes the "what's open" role of [`v8-x-overlay-2026-07-20.md`](v8-x-overlay-2026-07-20.md) §3–§4
> (that file stays the v8.x **docket** record). Canonical counts: [`../FRAMEWORK-FACTS.md`](../FRAMEWORK-FACTS.md).
> Repo state is the source of truth; Notion + Linear are mirrors.

## How this was built

1. **Verify-first sweep (W40).** Every open item from `docs/product/backlog.md` (§Planned RICE table),
   the v8.x overlay + W40 reconcile, `must-have-cadence-followups.md`, all `state.json` in-flight
   features, and the Notion *Product Backlog* DB was checked against code, `state.json`, and merged PRs.
   Since the last reconcile (2026-07-23) main received **78 commits but zero feature/plan work** —
   only cron snapshots and ops fixes — so the plan *content* held, but **8 calendar items lapsed**.
2. **One RICE scale.** The product backlog (0–20) and framework plans (raw, e.g. T1 = 53.3) used
   incompatible scales, so everything was re-scored on one formula:
   **RICE = Reach (0–1, share of users *or* framework surface) × Impact (0.25 / 0.5 / 1 / 2 / 3) ×
   Confidence (0–1) ÷ Effort (person-weeks, floor 0.1)**. Prior scores are kept in Notion notes.
   **All scores are T2 (declared judgment), not instrumented.**
3. **Horizon.** *Now* = overdue, or RICE ≥ 1.0 and not gated · *Next* = RICE 0.25–1.0, or launch-gated ·
   *Later* = RICE < 0.25, or blocked. Ties broken by RICE.

**Totals:** 53 open items — 22 Now · 16 Next · 15 Later (8 overdue · 10 operator · 22 dev-ready ·
4 in progress · 3 launch-gated · 6 blocked).

## Prioritized list

### Now — do these first — overdue, security, or RICE ≥ 1.0

| # | RICE | Item | Gate | Tracker |
|---|---|---|---|---|
| 1 | 16 | **OPS-B20** — Rotate WORKFLOW_PR_TOKEN PAT (cron bot-PR auth) | ⏰ overdue | cadence B20 |
| 2 | 12.6 | **SEC-FIT-202** — Enable RLS on Supabase cohort_stats + apply advisor SQL | 👤 operator | FIT-202 |
| 3 | 5.4 | **OPS-B19** — Record Option-B bot-PR soak verdict | ⏰ overdue | cadence B19 |
| 4 | 5.4 | **AN-FIT-203** — Mark GA4 key events as conversions (unblocks FIT-159 T11) | 👤 operator | FIT-203 / D-2 |
| 5 | 5 | **SEC-TLS-ENV** — Remove NODE_TLS_REJECT_UNAUTHORIZED=0 from shell env; update + log in Vercel CLI | 👤 operator | found 2026-10-27 |
| 6 | 4.8 | **OPS-DEPLOY-TOKEN** — Rotate FITTRACKER2_DEPLOY_TOKEN (Vercel-side PAT; not needed while FT2 is public, required if it goes private) | ⏰ overdue | memory |
| 7 | 4.5 | **WEB-FIT-204** — Submit fitme-story to Google Search Console + sitemap | 👤 operator | FIT-204 |
| 8 | 3.5 | **OPS-B3** — GA4 anomaly check (event volume + funnel breaks) | ⏰ overdue | cadence B3 |
| 9 | 2.7 | **IOS-L352** — Dark-mode simulator walkthrough + selection-state contrast | 👤 operator | backlog L352 |
| 10 | 2.4 | **UCC-FIT-66** — UCC passkey cutover: set UCC_AUTH_MODE=passkey in prod | in progress | FIT-66 |
| 11 | 2 | **OPS-SSD** — Replace DevSSD hardware (fails verifyVolume after reformat) | 👤 operator | memory |
| 12 | 1.8 | **WEB-NEXT-16.4** — Unblock fitme-story #273 (Next 16.4.3): fix 19 test-file type errors | dev-ready | fitme-story #273 |
| 13 | 1.8 | **IOS-L353** — AX5 Dynamic Type simulator verification (@ScaledMetric) | 👤 operator | backlog L353 |
| 14 | 1.68 | **OPS-B21** — External Audit #3 + redefine audit cadence | ⏰ overdue | B21 · FIT-201 (High) · FIT-87/125/126 |
| 15 | 1.6 | **OPS-B22** — Data Freshness Audit #1 (N6) | ⏰ overdue | cadence B22 |
| 16 | 1.5 | **FW-F16-BACKFILL** — try-repo fixture dirs for SCHEMA_DIFF + CSV_TAXONOMY_DRIFT + GA4_MCP_DISCONNECTED | dev-ready | backlog High |
| 17 | 1.35 | **FW-DEVGUIDE-PROMOTE** — DEV_GUIDE_VERSION_DRIFT advisory→enforced decision | ⏰ overdue | FRAMEWORK-FACTS |
| 18 | 1.33 | **OPS-B4** — Quarterly cross-layer test-discipline audit (B4 overdue + B5 due 11-13) | ⏰ overdue | cadence B4/B5 |
| 19 | 1.28 | **FW-T1** — GATE_TEST_MISSING meta-gate (build + calibrate) | dev-ready | FIT-149 |
| 20 | 1.2 | **HADF-FIT-212** — HADF Phase 2-bis API-tier decision | 👤 operator | FIT-212 |
| 21 | 1.2 | **PROD-APPSTORE** — App Store assets + Apple Developer Program (5 remaining) | in progress | FIT-17/18/134 |
| 22 | 1.17 | **FW-GCZ-LOCALITY** — GATE_COVERAGE_ZERO: stop false-alarming when commits happen in another clone | dev-ready | new 2026-10-27 |

### Next — RICE 0.25–1.0, or launch-gated

| # | RICE | Item | Gate | Tracker |
|---|---|---|---|---|
| 23 | 1.8 | **PROD-SENTRY** — Sentry full integration (F21) | 🚀 launch-gated | FIT-136 / FIT-150 |
| 24 | 0.9 | **FW-W9-REEVAL** — W9 calibration re-eval (0 concurrency offers since the 07-24 organics fix) | dev-ready | W9 calibration.md |
| 25 | 0.75 | **AUD-FIT-48** — Tier 3.3 external replication invitation | 👤 operator | FIT-48 / #142 |
| 26 | 0.72 | **TC-T4-CLOSE** — T4 iOS snapshots close-out: SNAPSHOT_MODE=verify gating + case study | in progress | FIT-152 |
| 27 | 0.5 | **WEB-272** — Merge fitme-story #272 (markdown-it bump, all green) | dev-ready | fitme-story #272 |
| 28 | 0.45 | **PLAN-HYGIENE** — Plan-doc hygiene: reconcile ui-ux plan (stale 05-24) + strike shipped E-1/E-6 | dev-ready | overlay §5 |
| 29 | 0.45 | **WEB-FIT-135** — Control-room design-system drift: 16 slate-* in knowledge/ + table/ | in progress | FIT-135 |
| 30 | 0.36 | **PROD-SR-PR2** — Smart Reminders behavioural learning PR-2 | 🚀 launch-gated | FIT-131 |
| 31 | 0.32 | **PROD-SUPERSETS** — Supersets / circuit training | dev-ready | Notion #50 |
| 32 | 0.32 | **PROD-CUSTOM-EX** — Custom exercise creation | dev-ready | Notion #51 |
| 33 | 0.3 | **PROD-PASSCODE** — Passcode fallback (non-biometric unlock) | dev-ready | Notion #60 |
| 34 | 0.28 | **PROD-WIDGETS** — Home-screen widgets | dev-ready | Notion #58 |
| 35 | 0.27 | **DOC-FIT-69** — kill_criteria_resolution backfill on 54 case studies | dev-ready | FIT-69 |
| 36 | 0.27 | **PROD-ANDROID** — Android app research (native vs cross-platform decision) | dev-ready | Notion #19 |
| 37 | 0.25 | **OPS-D4** — Delete legacy com.regevba.FitTracker Firebase entry | 👤 operator | D-4 |
| 38 | 0.19 | **PROD-CX** — CX system (reviews, NPS, follow-up, public roadmap) | 🚀 launch-gated | Notion #21 + #71–79 |

### Later — RICE < 0.25, or blocked

| # | RICE | Item | Gate | Tracker |
|---|---|---|---|---|
| 39 | 0.48 | **TC-PGTAP** — pgTAP/RLS test harness for backend/ | ⛔ blocked | pairs FIT-202 |
| 40 | 0.3 | **TC-T9-T2** — Key-rotation chaos test | ⛔ blocked | FIT-157 |
| 41 | 0.16 | **PROD-CHART-EXPORT** — Chart export (image/PDF) | dev-ready | Notion #55 |
| 42 | 0.14 | **PROD-CHART-COMPARE** — Chart period-vs-period comparison | dev-ready | Notion #56 |
| 43 | 0.08 | **PROD-WATCH** — Apple Watch complication | dev-ready | Notion #57 |
| 44 | 0.07 | **PROD-DEXA** — DEXA + body composition import | dev-ready | Notion #24 |
| 45 | 0.06 | **PROD-PHOTO-FOOD** — Photo food logging + AI meal suggestions | dev-ready | Notion #53/#54 |
| 46 | 0.05 | **PROD-HEALTH-APIS** — Health APIs beyond Garmin (Whoop/Oura/Fitbit/Samsung) | ⛔ blocked | Notion #23 |
| 47 | 0.05 | **PROD-MEAL-TIMING** — Meal timing optimization | dev-ready | Notion #52 |
| 48 | 0.05 | **HADF-NEXT** — HADF next phase (RQ4 pre-registration first) | ⛔ blocked | FIT-124/118–123/130/68 |
| 49 | 0.03 | **PROD-OTP** — Phone OTP registration | dev-ready | Notion #61 |
| 50 | 0.03 | **PROD-IPAD** — iPad layouts | dev-ready | Notion #59 |
| 51 | 0.03 | **PROD-SKILLS** — In-app skills feature | dev-ready | Notion #26 |
| 52 | 0.02 | **PROD-BLOOD** — Blood test reader (OCR + regulatory) | ⛔ blocked | Notion #25 |
| 53 | 0.01 | **ORCHID-R** — Orchid v1.5 Track R (SoC Phase 5 + Chisel RTL) | ⛔ blocked | orchid-v1-5 |

## Reconciliation findings (2026-10-27)

- **Overdue cadence (none were executed):** B19 Option-B soak verdict (08-10), B21 External Audit #3
  (08-05), B22 Data Freshness Audit #1 (08-12), B4 test-discipline audit (08-13),
  DEV_GUIDE_VERSION_DRIFT promote decision (~08-07), B20 `WORKFLOW_PR_TOKEN` rotation (~10-11),
  B3 daily GA4 anomaly check (never run). T1 `GATE_TEST_MISSING` date-gate (08-22) passed — now dev-ready.
- **Deploy-token status unknown, mirror staleness explained:** `FITTRACKER2_DEPLOY_TOKEN` passed its recorded 09-13 expiry, but FitTracker2 is a **public** repo and GitHub accepts a clone with an invalid token, so builds succeed either way and can't reveal it. The mirror went 91 days stale because fitme-story had **no production deploy between 07-28 and 10-27**, not because of the token; refreshed today via fitme-story #274 (health endpoint 200).
- **Telemetry false alarm:** `GATE_COVERAGE_ZERO` flagged all 18 write-time gates as "silent 94d"
  only because no commit was made in this clone since 07-24; the try-repo harness (65 pass) proved
  them alive → new item FW-GCZ-LOCALITY.
- **W9:** 0 `concurrency_offer` rows since the 2026-07-24 organics fix → FW-W9-REEVAL.
- **T4 (FIT-152):** all 3 tasks complete but feature still `implement` → close-out item.
- **Notion Product Backlog was ~5 months stale:** 26 rows read Backlog/Planned for work that shipped
  (GA4, GDPR deletion + export, push, onboarding, food search, barcode, Google Sign-In, password reset,
  trend alerts, exercise search, program customization, AI feedback loop, chart goal lines + tooltip,
  readiness breakdown, 1RM, cross-repo sync, …) → marked **Done** with evidence. Code Connect → Won't-Do
  (Figma Pro plan). 30 new rows added; 23 open rows re-scored.
- **Genuinely unbuilt (verified by code grep):** supersets, custom exercises, widgets, Watch,
  photo food logging, chart export/comparison, passcode fallback, iPad layouts, phone OTP.
- **Linear not synced** — the Linear MCP connector needs re-authorization; the 59 open Linear issues
  are referenced by FIT-id above but their status was not changed this pass.

## Not listed (parked / icebox, triggers re-checked)

FIT-138 3D diagram (Won't-Do) · V8-I1–I7 icebox (no trigger fired) · Wear OS · web dashboard ·
social · meal-photo AI recognition · BP / respiratory / sleep-stage tracking · multi-language ·
offline conflict UI · dev-env R16/R19–R24 (launch / Q3-gated).
