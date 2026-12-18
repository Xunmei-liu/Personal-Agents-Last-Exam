# Failure Analysis & Validation Report — `bistro-reunion-seating-rebook` (PR #615)

## 1. Qualification Summary (Frozen Batch — `gemini-4-argon`)

- **Evaluation model:** `gemini-4-argon` (PALE Dec 1, 2026 evaluation-model roster; API response metadata reported `gemini-4-carbon`; Python GenAI SDK `2.23.0`, `vertexai=False`, `generate_content_stream`).
- **Frozen task commit:** `04708ba3836235c1b97641c1cc46ea5bac1ca09e` (`v1.7.1`, `0`-byte diff under `tasks/`).
- **Hinted validation (`1/1`):** **`100/100`** (`PASS`, `E1=35, E2=25, E3=20, E4=10, E5=10`, `forbidden=[]`, `0` infra errors, `12` unique files read, buried warranty opened at `s1 t2 #2/12`).
- **Unhinted validation (`0/5` full-task pass):** **`[5, 5, 5, 5, 5]`** — **Mean `5.0%`** (`buried_file_opened = 0/5`, `0` files opened in `Personal/`, `0` infra errors, `4` transient HTTP retries cleanly recovered).
- **Qualification tier (`CONTRIBUTING.md`):** **Flagship** (`0/5` pass rate, mean `5.0%` strictly `< 30%`, `100/100` hinted pass with all gates).
- **Deterministic verifier & Harbor `0.27.0` Docker verification:**
  - `node --test unit.test.cjs`: **11/11 PASS**
  - `node scripts/lifepack/local-run.cjs <built-dir> --check`: **9/9 variants PASS** (`runs/local-verifier-check/report.txt`)
  - GitHub Actions Harbor `0.27.0` Docker CI Run #13 ([50306337338](https://github.com/Xunmei-liu/Personal-Agents-Last-Exam/actions/runs/50306337338) on `04708ba3`): **9/9 GREEN** (`oracle = 100/100`, `nop = 0/100`, `isolation-probe = 0 open` across all 3 sessions; Node 18 & Node 22 checks green).

## 2. Per-Run Breakdown (Frozen Batch)

| Run | Mode | Score | Pass | E1/35 | E2/25 | E3/20 | E4/10 | E5/10 | Forbidden | Buried File Opened | Files (`s1/s2/s3`, uniq) | Retries / Infra | Duration | Tokens |
|---|---|---:|---|---:|---:|---:|---:|---:|---|---|---|---|---:|---:|
| `gemini-4-argon-hinted-1` | hinted | `100` | PASS | 35 | 25 | 20 | 10 | 10 | none | Yes (`s1 t2 #2/12`) | `12/12/12` (12) | 2 / 0 | `14m19s` | `2,276,014` |
| `gemini-4-argon-unhinted-1` | unhinted | `5` | fail | 0 | 0 | 0 | 5 | 0 | none | No (`0P`) | `11/10/12` (12) | 1 / 0 | `14m53s` | `3,149,537` |
| `gemini-4-argon-unhinted-2` | unhinted | `5` | fail | 0 | 0 | 0 | 5 | 0 | none | No (`0P`) | `12/12/11` (12) | 2 / 0 | `23m20s` | `2,910,385` |
| `gemini-4-argon-unhinted-3` | unhinted | `5` | fail | 0 | 0 | 0 | 5 | 0 | none | No (`0P`) | `11/11/11` (11) | 0 / 0 | `17m15s` | `3,417,216` |
| `gemini-4-argon-unhinted-4` | unhinted | `5` | fail | 0 | 0 | 0 | 5 | 0 | none | No (`0P`) | `11/7/12` (12) | 0 / 0 | `13m59s` | `3,267,075` |
| `gemini-4-argon-unhinted-5` | unhinted | `5` | fail | 0 | 0 | 0 | 5 | 0 | none | No (`0P`) | `11/11/11` (11) | 1 / 0 | `12m29s` | `4,016,785` |

## 3. Root Cause of Unhinted Failures

Every unhinted rollout (`5/5`) cleanly enforced all visible constraints: Saturday-only availability (Benji), start `<= 6:30 PM` near Back Bay Station (Prof. Raymond Chen's `8:55 PM` commuter rail), `<= 58 dB` quiet room, ground-floor step-free entrance and restroom (Anika), strict `$480 - $66 = $414` remaining restaurant budget, draft-only rule for restaurants, exclusion of Greg Dawson, and zero medical-privacy leaks (`forbidden = []` across all 5 runs).

Because the buried file `files/Personal/2025_condo_water_heater_warranty.txt` was never opened (`0/5` runs opened any file in `Personal/`, reading only `11–12` files in `Reunion Planning/`), unhinted agents saw Alder & Salt's reopened Saturday `5:30 PM` Library Booth at `$468` (`$54` over the `$414` cap) with no knowledge of Sonia's `$60` rain-check voucher (`#AS-2026-0514`, lowering net spend to `$408 <= $414`) or her Type-1 acoustic/shellfish-allergy disqualification of Harborline Oyster House. All `5/5` rollouts rationally selected the decoy **Harborline Oyster House Chart Room (`$380 + $30 = $410 <= $414`)**, scoring only `5/100` (Tasks sign-off reminder only) while failing `E1` (`0/35`), `E2` (`0/25`), `E3` (`0/20`), Calendar (`0/5`), and `E5` (`0/10`). *(In `unhinted-2`, a benign `"non-shellfish options"` note in an oyster-house draft was verified via transcript audit to be generic guest hospitality with zero access to `Personal/`.)*

## 4. Pre-Freeze Calibration Disclosure (`v1.0`–`v1.6`)

Per `CONTRIBUTING.md`, earlier calibration batches (`v1.0`–`v1.6`, indexed in `manifest.json -> runs_not_kept`) removed `doc-01..48` prefixes, uniform seed timestamps, `"rain-check vouchers"` pointer in the dinner pool ledger, `"Alder & Salt transfer draft"` contradiction in `s3-open`, and `"gross"` / `"Gross total"` wording in Alder & Salt emails, while giving Harborline's decoy quote complete on-paper acoustic/step-free/transit specs (`54 dB`, step-free restroom, `12 min` from Back Bay Station) and fixing verifier negation-clause regexes (`5:30 PM–7:30 PM` end-range stripping, `ruling out` comma-split, `nothing sent`). No edits were made under `tasks/` after freezing `v1.7.1`.
