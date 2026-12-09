# Project Freeze Record and Restart Guide (2026-12-08)

> **Status: FROZEN.** As of 2026-12-08 the FitMe project (FitTracker2 + fitme-story + satellite repos)
> is in freeze mode. Every paid cloud service has been shut down, every credential that could cost
> money or reach data has been revoked or deleted, and every scheduled job (local and remote) has been
> stopped. The public website `fitme-story.vercel.app` stays online on Vercel's free Hobby plan.
>
> This file is the single source of truth for the freeze. It supersedes the "current state" columns of
> [`cloud-cost-optout-and-secret-hygiene-runbook-2026-11-08.md`](cloud-cost-optout-and-secret-hygiene-runbook-2026-11-08.md),
> which remains the historical audit. Secret **values** never appear here: names, IDs and dates only.
>
> Evidence legend: **VERIFIED** = checked by API/CLI on 2026-12-08. **OPERATOR** = done by the
> operator in a web console and reported, not machine-verifiable from here.

---

## 1. What is still running (intentionally)

| Thing | Plan | Why it stays |
|---|---|---|
| `fitme-story.vercel.app` (Vercel project `fitme-story`, team `regevba-3729s-projects`) | Hobby (free) | Public portfolio / case-study site. Static showcase pages work with no backend. |
| Control Room (`/control-room/*`) | Password-only (`UCC_AUTH_MODE=basic`, `DASHBOARD_USER`/`DASHBOARD_PASS`) | Passkey sign-in needed Upstash Redis, which was deleted. |
| Vercel Blob store `ucc-audit-log` | Free (Hobby quota) | Holds the last sanitized audit-log export. No longer written to. |
| GitHub repos (all) | Free personal account | Source of truth. Nothing is archived or deleted. |
| Supabase project `hwbbdzwaismlajtfsbed` | Free, **paused** | Can be restored; see §5. |
| Firebase project `fitme-467e7` | Spark (free), no billing | iOS client config. |
| Apple Developer membership | $99/yr | Kept on purpose (needed to ship the iOS app). |

## 2. What was shut down

| Service | Action | Date | Evidence |
|---|---|---|---|
| Upstash Redis `Regev-upstash-kv-red-diamond` ("Fixed 250MB", $10/mo + $5/read region) | Store deleted; `KV_*` / `REDIS_URL` env vars removed from fitme-story | 2026-12-08 | VERIFIED (gone from `/v1/storage/stores`) |
| Railway `fittracker-ai-production` (FastAPI AI engine) | Service removed | 2026-12-08 | VERIFIED (`/health` → 404). OPERATOR: subscription cancelled |
| Google Cloud billing account `0155A2-CA5F37-82081D` | Unlinked from all 4 projects (`project-3b048f62-…`, `gen-lang-client-0093692504`, `fitme-467e7`, `fitme-490515`) | 2026-12-08 | VERIFIED (`billingEnabled=False` on all) |
| Gemini API key `New.HADF.APIkey` | Deleted | 2026-12-08 | VERIFIED (0 API keys in `gen-lang-client-0093692504`) |
| AWS account `988661375201` | Resources deleted, account closure requested | 2026-12-08 | OPERATOR (no AWS credentials ever existed locally) |
| Figma | Already on Starter (free); no personal access tokens exist | 2026-12-08 | VERIFIED (Figma MCP `whoami` → `starter`); OPERATOR (no PATs) |
| Google One / Gemini AI Plus | Cancelled | 2026-11-11 | Gmail receipt |
| OpenAI, Anthropic, Mistral, Vercel AI Gateway, Google (HADF benchmark keys) | Revoked / disabled / deleted | 2026-12-08 | OPERATOR |

## 3. Credentials: final state

**Deleted / revoked (2026-12-08):**
- GitHub Actions secrets: `FIGMA_ACCESS_TOKEN` (FitTracker2, fitme-story), `CI_DB_PASSWORD` (fittracker-backend). VERIFIED.
- GCP service-account key on `ga4-mcp-reader@fitme-490515` (0 user-managed keys left on any SA). VERIFIED.
- Local files: `~/.config/ga4-mcp/service-account.json`, `fittracker-ai/.env` (held `SUPABASE_SERVICE_KEY`), `fitme-story/.env.local` (`VERCEL_OIDC_TOKEN`), and both HADF backup env files under `backups/FitTracker2-backups/2026-06-0{3,7}-hadf-*/`. VERIFIED.
- Vercel env: `UCC_AUTH_MODE` changed `both` → `basic`; Upstash vars removed with the store. VERIFIED.

**Remaining by design (inert or needed for the live site):**

| Name | Where | Notes |
|---|---|---|
| `WORKFLOW_PR_TOKEN` | FitTracker2 secret | Used only by the (now disabled) cron workflows. Next expiry ~2027-01-27; let it lapse. |
| `GOOGLESERVICE_INFO_PLIST_BASE64` | FitTracker2 secret | Firebase *client* config, not a server secret. |
| `FT2_REPO_TOKEN`, `VERCEL_AUTOMATION_BYPASS_SECRET` | fitme-story secrets | Cross-repo sync + preview checks. |
| `FITTRACKER2_DEPLOY_TOKEN`, `UCC_SESSION_SECRET`, `CRON_SECRET`, `UCC_BOOTSTRAP_ADMIN_TOKEN`, `BLOB_READ_WRITE_TOKEN`, `DASHBOARD_USER`, `DASHBOARD_PASS`, `UCC_ALLOWED_EMAILS` | Vercel env (fitme-story) | Live-site internals. FT2 is public, so builds do not need the deploy token. |
| Firebase iOS + Browser API keys | GCP `fitme-467e7` | Public-by-design client identifiers. |
| Supabase service-role key | Supabase (server side) | Unusable while the project is paused. **Rotate before any restore.** |
| SSH auth key + 2 signing keys (YubiKey, Secretive) | GitHub account | Personal; unrelated to cost. |

No deploy keys, webhooks or outside collaborators exist on any of the 11 `Regevba` repos (VERIFIED 2026-12-08).

## 4. Background jobs stopped

| Job | Where | How it was stopped | Re-enable |
|---|---|---|---|
| 12 scheduled GitHub Actions workflows: `audit-prompts-weekly`, `contract-fixtures-weekly`, `daily-checkpoint`, `dependency-audit-weekly`, `framework-status-weekly`, `gitleaks`, `integrity-cycle`, `mutation-test`, `orphan-tests-weekly`, `pip-audit`, `ucc-audit-log-sync`, `weekly-backup` | FitTracker2 | `gh workflow disable <file> -R Regevba/FitTracker2` | `gh workflow enable <file> -R Regevba/FitTracker2` |
| Dependabot version updates | FitTracker2 `.github/dependabot.yml` | `open-pull-requests-limit: 0` on every ecosystem | Restore the previous limits (git history of this file) |
| Vercel cron `/api/cron/sync-audit-log` (daily 05:13) | fitme-story `vercel.json` | `crons` removed (it read from the deleted Redis) | Re-add the `crons` entry after restoring Redis |
| Google Analytics 4 + Vercel Speed Insights on the website | fitme-story `src/app/layout.tsx` + Vercel env `NEXT_PUBLIC_GA_ID` | Components removed, env var deleted | Restore the components + env var |
| `com.fittracker.daily-integrity-checkpoint` | macOS launchd (`~/Library/LaunchAgents`) | `launchctl bootout` + plist renamed `*.disabled` | Rename back + `launchctl bootstrap gui/$(id -u) <plist>` |
| `com.fitme.hadf-phase2bis-backup` | macOS launchd | Already `.disabled` since 2026-06 | n/a |

PR-triggered CI workflows (build, test, integrity) remain enabled: they only run when someone pushes, so they do no background work.

## 5. Restart guide (thawing the project)

Do these in order; each is independent of the ones after it.

### 5.0 Local tooling removed on 2026-12-08 (restore before step 1)

To free ~19 GB of internal storage during the freeze, these regenerable items were deleted from the Mac:
- **All iOS/watchOS simulator runtimes + devices.** Reinstall the iOS runtime from Xcode → Settings → Components (≈8 GB); devices are recreated automatically. FitMe has no watchOS target.
- **Xcode build output** (`.build/DerivedData`) and the **Swift package cache**. The next build re-fetches packages pinned in `Package.resolved`.
- **`fitme-story/node_modules`** and the global npm download cache. Run `npm ci` in `fitme-story` (and `website/`, `dashboard/` as needed).
- **Ollama auto-start** (`~/Library/LaunchAgents/homebrew.mxcl.ollama.plist` → `.disabled`). Re-enable only if needed: `brew services start ollama`.

The project's Python venvs (`.build/venv`, `ai-engine/.venv`) and all `backups/` were kept. HADF Phase 2 raw data was committed to `.claude/shared/hadf/phase2-raw/` before the cleanup (PR #1272).

1. **Re-enable automation.** `gh workflow enable` each workflow in §4; restore Dependabot limits; reload the launchd job. Rotate `WORKFLOW_PR_TOKEN` first if it has expired (cron PRs fail silently with a dead token; see `token-security-audit` notes in the 10-29 runbook).
2. **Website analytics.** Re-add `NEXT_PUBLIC_GA_ID` in Vercel and restore `<GoogleAnalytics>` / `<SpeedInsights>` in `src/app/layout.tsx`, then deploy production.
3. **Control Room passkeys + audit log.** Provision a new Upstash Redis via Vercel Marketplace (`vercel integration add upstash`; this auto-injects `KV_REST_API_*`), set `UCC_AUTH_MODE=both`, re-add the `crons` entry in `vercel.json`, deploy, then re-register passkeys (old registrations were lost with the store). Bootstrap flow: `docs/setup/ucc-passkey-auth-setup-guide.md`.
4. **Backend (Supabase).** Restore project `hwbbdzwaismlajtfsbed` from the dashboard, immediately rotate the service-role key, re-run `get_advisors`, then recreate `fittracker-ai/.env` from the new key. Recreate the `CI_DB_PASSWORD` secret in `fittracker-backend` if its CI is needed.
5. **AI engine.** Redeploy `fittracker-ai` on Railway (or another host) from the GitHub repo. The iOS app falls back to on-device recommendations until then.
6. **Google Cloud.** `gcloud billing projects link <project> --billing-account=0155A2-CA5F37-82081D` only for projects that need paid APIs. Set a budget alert first. For GA4 reads, create a new key for `ga4-mcp-reader@fitme-490515` and save it to `~/.config/ga4-mcp/service-account.json`.
7. **LLM / HADF benchmarks.** Create new provider keys (OpenAI, Anthropic, Google, Mistral, xAI, Vercel AI Gateway) per `docs/master-plan/hadf-phase2bis-key-acquisition-runbook-2026-05-25.md`, into a gitignored `.env.local`. Turn on spend limits, not auto-recharge.
8. **Figma.** Create a new PAT only if Code Connect is ever re-attempted (needs an Organization plan; see the 2026-06-15 decision in `CLAUDE.md`).

## 6. Final checks still on the operator

- Final invoices from Upstash (via Vercel) and Railway for December usage.
- AWS closure confirmation email (closed accounts can be reopened for 90 days).
- Google Cloud billing console: confirm no residual balance from the 2026-07 → 11-17 suspension period.
- Supabase: decide whether to delete the paused project (permanently disables the service-role key).

## 7. Final review (2026-12-08, end of day)

Live re-check of every layer after the freeze work above.

**Verified OK**
- Vercel: Hobby plan; `UCC_AUTH_MODE` set (Production + Preview), Control Room on Basic auth; 0 Vercel crons; no GA / Speed Insights on the live site; no `KV_*` / GA env vars.
- Google Cloud: billing unlinked on all 4 projects; 0 user service-account keys; 0 API keys.
- GitHub: 12/12 FT2 scheduled workflows disabled; Dependabot `open-pull-requests-limit: 0` (FT2); automated security-fix PRs disabled in FT2 + fitme-story (re-enable: `gh api -X PUT repos/Regevba/<repo>/automated-security-fixes`); freeze notices in all 6 READMEs (FT2, fitme-story, orchid, fitme-showcase, fittracker-backend, fittracker-ai).
- Local: no FitMe / Ollama launchd jobs loaded; GA4 service-account JSON, `fittracker-ai/.env`, `fitme-story/.env.local`, HADF `.env.local.save*` backups and a June leaked `.env.production.local` in `backups/SSD-backup-2026-05-03/` deleted.
- macOS: SIP, Gatekeeper, FileVault, firewall on; no MDM, sshd or screen sharing; no outbound sockets from shell/Python/Node/Ollama. Suggested (needs sudo, not applied): firewall stealth mode, remove the python3/ruby incoming-allow exceptions, turn off AirPlay Receiver (ports 5000/7000).
- **External DevSSD (Crucial X10) failed `diskutil verifyVolume` (exit 8, overallocation).** Do not store or move project data on it until it is reformatted and passes verification.

**Open at freeze**
- **Railway was still serving** `fittracker-ai-production.up.railway.app/health` → 200 after it was reported offline. Operator must delete the Railway project (not just stop it) and confirm `/health` no longer answers. Nothing else depends on it: no GitHub secrets/variables or Vercel env vars reference Railway; only the iOS client URL (`FitTracker/AI/AIEngineClient.swift`) does, and it falls back to on-device logic.
- **Open PRs:** 4 low-severity `minimatch 11.0.10` lockfile bumps left open (FT2 #1265 #1266 #1267, fitme-story #278). 8 others closed at freeze (FT2 #1222 #1226 #1227 #1230 #1235 #1252 — superseded ledger drafts + style-dictionary; fitme-story #272 #275) — branches kept, reopenable.
- **Unpatched alerts:** FT2 has 16 high + 2 medium `tar` (fix ≥ 8.0.0, major bump) in `dashboard/` and `website/` lockfiles — build-time only, no Dependabot PR. Fix after thaw with a local build check.

**Freeze PRs:** #1232 (runbook), #1270 (this doc + Dependabot stop), #1271 (local docs + final ledgers), #1272 (HADF Phase 2 raw), #1273 (§5.0), fitme-story #279 (GA / Speed Insights / cron removal).
