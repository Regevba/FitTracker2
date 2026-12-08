# HADF Phase 2 — raw fingerprint observations

Preserved 2026-12-08 at project freeze. Before this, these files existed only in local backups
(`backups/FitTracker2-backups/2026-05-08-hadf-preservation/raw-data/`); git held only the derived
`../phase2-fingerprint-summary.json`.

| File | Rows | Status |
|---|---|---|
| `phase2-fingerprint-raw.locked-700-fires1to7.jsonl` | 700 | **Locked analysis dataset** (fires 1–7) behind the summary + case study |
| `phase2-fingerprint-raw.contaminated-100-fire8-broken-venv.jsonl` | 100 | Excluded: fire 8 ran with a broken venv |
| `phase2-fingerprint-raw.contaminated-100-fire9-missing-env-keys.jsonl` | 100 | Excluded: fire 9 ran with missing env keys |

Fields: `call_id, endpoint, model, ok, output_tokens, prompt_nonce, run_id, tag, timestamp_utc,
total_latency_ms, tps, ttft_ms`. No credentials or personal data. Integrity: `MANIFEST.sha256`.
Case study: `docs/case-studies/hadf-phase2-cloud-fingerprinting-case-study.md`.
