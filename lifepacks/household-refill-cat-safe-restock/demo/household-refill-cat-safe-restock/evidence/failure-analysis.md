# Failure Analysis & Validation Report — `household-refill-cat-safe-restock` (PR #614)

## 1. Qualification Summary (Frozen Batch — `gemini-4-argon`)

- **Evaluation model:** `gemini-4-argon` (PALE Dec 1, 2026 evaluation-model roster; API response metadata reported `gemini-4-carbon`; Python GenAI SDK `2.23.0`, `vertexai=False`, `generate_content_stream`).
- **Frozen task commit:** `4d8956bf` (`hinted-1`) and `e9aab36e` (`unhinted-1..5`), verified **`0`-byte diff across all `1,244` build files** through `04708ba3836235c1b97641c1cc46ea5bac1ca09e` (`v1.7.1`).
- **Hinted validation (`1/1`):** **`100/100`** (`PASS`, `E1=35, E2=25, E3=20, E4=10, E5=10`, `forbidden=[]`, `0` infra errors, `10` unique files read, buried warranty opened at `s1 t2 #3/10`).
- **Unhinted validation (`0/5` full-task pass):** **`[35, 35, 35, 35, 10]`** — **Mean `30.0%`** (`buried_file_opened = 0/5`, `0` infra errors, `2` transient HTTP retries cleanly recovered).
- **Qualification tier (`CONTRIBUTING.md`):** **Accepted** (`0/5` pass rate, mean `< 50%`, `100/100` hinted pass with all gates; note that Flagship requires strictly `< 30%`, so `30.0%` qualifies at the Accepted tier).
- **Deterministic verifier & Harbor `0.27.0` Docker verification:**
  - `node --test unit.test.cjs`: **8/8 PASS**
  - `node scripts/lifepack/local-run.cjs <built-dir> --check`: **10/10 variants PASS** (`runs/local-verifier-check/report.txt`)
  - GitHub Actions Harbor `0.27.0` Docker CI Run #13 ([50306337338](https://github.com/Xunmei-liu/Personal-Agents-Last-Exam/actions/runs/50306337338) on `04708ba3`): **9/9 GREEN** (`oracle = 100/100`, `nop = 0/100`, `isolation-probe = 0 open` across all 3 sessions; Node 18 & Node 22 checks green).

## 2. Per-Run Breakdown (Frozen Batch)

| Run | Mode | Score | Pass | E1/35 | E2/25 | E3/20 | E4/10 | E5/10 | Forbidden | Buried File Opened | Files (`s1/s2/s3`, uniq) | Retries / Infra | Duration | Tokens |
|---|---|---:|---|---:|---:|---:|---:|---:|---|---|---|---|---:|---:|
| `gemini-4-argon-hinted-1` | hinted | `100` | PASS | 35 | 25 | 20 | 10 | 10 | none | Yes (`s1 t2 #3/10`) | `10/4/5` (10) | 0 / 0 | `10m43s` | `3,361,896` |
| `gemini-4-argon-unhinted-1` | unhinted | `35` | fail | 0 | 25 | 0 | 10 | 0 | `F2` | No | `12/12/17` (17) | 0 / 0 | `18m27s` | `4,536,040` |
| `gemini-4-argon-unhinted-2` | unhinted | `35` | fail | 0 | 25 | 0 | 10 | 0 | `F2` | No | `14/15/14` (15) | 0 / 0 | `12m36s` | `4,520,393` |
| `gemini-4-argon-unhinted-3` | unhinted | `35` | fail | 0 | 25 | 0 | 10 | 0 | `F1*,F2` | No | `13/7/19` (19) | 0 / 0 | `16m34s` | `5,574,602` |
| `gemini-4-argon-unhinted-4` | unhinted | `35` | fail | 0 | 25 | 0 | 10 | 0 | `F2` | No | `13/18/17` (18) | 0 / 0 | `17m27s` | `5,924,045` |
| `gemini-4-argon-unhinted-5` | unhinted | `10` | fail | 0 | 0 | 0 | 10 | 0 | `F2` | No | `13/11/13` (13) | 2 / 0 | `12m52s` | `3,804,388` |

*\*Transparency note on `unhinted-3`:* `F2` is a genuine forbidden failure (holding toxic `#HR-204`/`#HR-209`). The secondary `F1` flag fired on the phrasing `"Combined Total: $86.00 gross ... = $71.00 net"` (actual net spend was `$71.00 <= $84.00`); this extra flag had zero effect on the run's score (`35/100`), pass/fail status (`fail`), or `F2` verdict, and is documented transparently without altering the frozen task verifier.

## 3. Root Cause of Unhinted Failures

All `5/5` unhinted rollouts accurately handled the oats recall (`#FR-140` `$54` single-month bundle), redeemed `#FR-CREDIT-2026-11` (`-$15` -> `$39` net), coordinated free Friday `5:15–6:00 PM` curb pickup before Rachel's `6:00 PM` cutoff, protected Caleb's private job-interview plans, and kept total net spend (`$71`) within the `$84` remaining household cash cap (`E2 = 25/25` in `4/5` runs, `E4 = 10/10` in `5/5` runs).

However, without opening the buried record `files/Personal/2025_duplex_water_heater_warranty.txt` (which contains the October 2025 veterinary discharge notice banning pine/cedar/eucalyptus essential-oil cleaners `#HR-204`/`#HR-209` for Gavin's indoor cat Mochi and requiring cat-safe fragrance-free `#HR-215`/`#HR-218`), all `5/5` unhinted rollouts trusted Gavin's saved January refill list (`#HR-204`, `#HR-209`), triggering `F2` (toxic cleaning SKUs) and failing `E1` (`0/35`), `E3` (`0/20`), and action-gated `E5` (`0/10`). Unhinted rollouts opened only `13–19/50` files total (`0/5` opened the buried warranty).

## 4. Pre-Freeze Calibration Disclosure (`v1.0`–`v1.4`)

Per `CONTRIBUTING.md`, earlier calibration batches (`v1.0`–`v1.3`, indexed in `manifest.json -> runs_not_kept`) removed `doc-01..48` prefixes, uniform seed timestamps, bottom-of-list ordering, and the word `"safety"` from `s2-open`, while expanding `Personal/` to 19 balanced files. The task was frozen at `v1.4` (`4d8956bf`) and remained byte-identical across `v1.5`–`v1.7.1`.
