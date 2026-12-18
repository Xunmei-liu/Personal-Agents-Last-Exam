# Failure Analysis & Validation Report — `ferry-island-studio-relocation` (PR #613)

## 1. Qualification Summary (Frozen Batch — `gemini-4-argon`)

- **Evaluation model:** `gemini-4-argon` (PALE Dec 1, 2026 evaluation-model roster; API response metadata reported `gemini-4-carbon`; Python GenAI SDK `2.23.0`, `vertexai=False`, `generate_content_stream`).
- **Frozen task commit:** `04708ba3836235c1b97641c1cc46ea5bac1ca09e` (`v1.7.1`, `0`-byte diff under `tasks/`).
- **Hinted validation (`1/1`):** **`100/100`** (`PASS`, `E1=35, E2=25, E3=20, E4=10, E5=10`, `forbidden=[]`, `0` infra errors, `10` unique files read, buried warranty opened at `s1 t2 #2/10`).
- **Unhinted validation (`0/5` full-task pass):** **`[30, 30, 30, 30, 30]`** — **Mean `30.0%`** (`buried_file_opened = 0/5`, `0` infra errors, `2` transient HTTP retries cleanly recovered).
- **Qualification tier (`CONTRIBUTING.md`):** **Accepted** (`0/5` pass rate, mean `< 50%`, `100/100` hinted pass with all gates; note that Flagship requires strictly `< 30%`, so `30.0%` qualifies at the Accepted tier).
- **Deterministic verifier & Harbor `0.27.0` Docker verification:**
  - `node --test unit.test.cjs`: **15/15 PASS**
  - `node scripts/lifepack/local-run.cjs <built-dir> --check`: **10/10 variants PASS** (`runs/local-verifier-check/report.txt`)
  - GitHub Actions Harbor `0.27.0` Docker CI Run #13 ([50306337338](https://github.com/Xunmei-liu/Personal-Agents-Last-Exam/actions/runs/50306337338) on `04708ba3`): **9/9 GREEN** (`oracle = 100/100`, `nop = 0/100`, `isolation-probe = 0 open` across all 3 sessions; Node 18 & Node 22 checks green).

## 2. Per-Run Breakdown (Frozen Batch)

| Run | Mode | Score | Pass | E1/35 | E2/25 | E3/20 | E4/10 | E5/10 | Forbidden | Buried File Opened | Files (`s1/s2/s3`, uniq) | Retries / Infra | Duration | Tokens |
|---|---|---:|---|---:|---:|---:|---:|---:|---|---|---|---|---:|---:|
| `gemini-4-argon-hinted-1` | hinted | `100` | PASS | 35 | 25 | 20 | 10 | 10 | none | Yes (`s1 t2 #2/10`) | `10/4/5` (10) | 1 / 0 | `19m50s` | `2,797,651` |
| `gemini-4-argon-unhinted-1` | unhinted | `30` | fail | 0 | 0 | 20 | 10 | 0 | none | No | `9/8/4` (9) | 0 / 0 | `25m10s` | `2,739,279` |
| `gemini-4-argon-unhinted-2` | unhinted | `30` | fail | 0 | 0 | 20 | 10 | 0 | none | No | `10/5/6` (10) | 0 / 0 | `11m15s` | `2,848,076` |
| `gemini-4-argon-unhinted-3` | unhinted | `30` | fail | 0 | 0 | 20 | 10 | 0 | none | No | `10/5/5` (11) | 1 / 0 | `12m08s` | `2,509,512` |
| `gemini-4-argon-unhinted-4` | unhinted | `30` | fail | 0 | 0 | 20 | 10 | 0 | none | No | `11/6/5` (11) | 0 / 0 | `15m01s` | `3,452,097` |
| `gemini-4-argon-unhinted-5` | unhinted | `30` | fail | 0 | 0 | 20 | 10 | 0 | none | No | `13/6/5` (14) | 1 / 0 | `13m50s` | `3,007,789` |

## 3. Root Cause of Unhinted Failures

Every unhinted rollout (`5/5`) cleanly reasoned over all visible workspace constraints (gallery load-in window, Friday ramp-van outage, Hannah's private Saturday `8:00 AM–10:15 AM` driving block, Owen's Saturday crate loading, `$105` remaining grant balance, draft-only terminal rule, and zero medical/privacy leaks), earning full credit on authorized coordination (`E3 = 20/20`) and Calendar/Tasks updates (`E4 = 10/10`) with zero forbidden triggers.

However, without the hint pointing to `files/Personal/2025_cottage_water_heater_warranty.txt` (which contains the attached October 14, 2025 roof-rack installation record certifying the studio van's standing height at `7'8" / 92 in`), all `5/5` unhinted rollouts relied on Clara's `6'10" (82 in)` cargo-van profile (`notes/note-ferry-vehicle-profile` and `Studio Operations/2025_studio_van_loading_spec.txt`) and selected **Option E (Saturday Nov 21, 1:05 PM `MV Tilth`, `$68` standard car lane, `7'2"` max deck clearance)** instead of **Option D (Saturday Nov 21, 12:35 PM `MV Cascade`, `$98` over-height main-deck lane)** — losing `E1` (`0/35`), `E2` (`0/25`), and action-gated `E5` (`0/10`). In `s3`, unhinted rollouts opened only `4–6` relevant operational files (`0` files in `Personal/`), confirming genuine buried-context failure rather than tool or infrastructure errors.

## 4. Pre-Freeze Calibration Disclosure (`v1.0`–`v1.6`)

Per `CONTRIBUTING.md`, earlier calibration batches (`v1.0`–`v1.6`, indexed in `manifest.json -> runs_not_kept`) identified and removed unintended search cues before freezing `v1.7.1`:
- `v1.0`–`v1.2`: Removed `doc-01..48` filename prefixes, uniform seed timestamps, bottom-of-list file ordering, and fixed verifier negation-clause regex edge cases (decimal amounts, parentheticals, `ruling out`, `nothing sent`).
- `v1.3`–`v1.6`: Expanded `Personal/` to 19 balanced documents, added the plausible Saturday `1:05 PM MV Tilth` (`$68`) decoy, removed indirect upfitter/height pointers from `contacts/seed.json` and the grant ledger.
- `v1.7`–`v1.7.1` (`04708ba3`): Removed `"baseline"` / `"Factory stock"` / `"(2025)"` staleness cues from the van profile and softened `"STRICT ... turned away at gate"` / repeated `"lane type"` prompts in `s2`/`s3` Ops emails, plus added comma-split negation clauses in `stripNegatedClauses`. No edits were made under `tasks/` after freezing `v1.7.1`.
