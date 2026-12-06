# evaluation_results.md — Visual Task Factory (Track 2)

**Team PixelProof** — Team Leader: Kirti Dixit · Member: Keshav Choudhary
**Site version:** v48 (built 6 December 2026, 11:27 UTC; build ID
`55a79778-bd7f-432f-bc34-a1c9bca2a608`; source fingerprint
`bf712b4d9470a9885faed522b8a62bfdc3997a853a1d2d91f5170d7411ea6830`;
`index.html` source 509,686 bytes; single-file export 3,159,509 bytes, MD5
`562e280e7edb3534193e296df06304b7`; manifest SHA-256
`85d88cc9dd7bdb2740dadf7cad37b3e817449f0224b73cec9bc1bcd1ffccea3e`)
**Date:** 6 December 2026
**Submission deadline:** 6 December 2026, 11:55 PM IST

## 1. Benchmark composition

| Family | Tasks | Notes |
| --- | --- | --- |
| Bar | 60 | Business dashboard charts, seeded |
| Line | 60 | Trend / dual-series, seeded |
| Pie | 60 | Share questions, seeded |
| Traffic | 60 | Traffic scenes, seeded |
| **Total** | **240** | **780 questions (3–4 per task)** |

- Every task carries its seed, full data table, all questions and reference
  answers. Regenerating from the seed reproduces the exact same task.
  Benchmark seeds are `3000 + i * 13`; task IDs are `vtf-bench-1` to
  `vtf-bench-240`.
- Verified by running the page's real engine functions in Node v24.22.1:
  exactly 240 tasks, **0 missing reference answers**, deterministic seed
  regeneration.
- Difficulty split: 80 tasks per difficulty band (across the L1–L4 level system:
  L1 Easy, L2 Medium, L3 Hard, L4 Expert — axis not from 0, scale-trap warning,
  close values, dual-series with gold line at L4).
- Exports are generated on demand in the browser: Pipeline PDF, Findings Report
  PDF, Real Gemini Results PDF, `dataset.json`, `questions.csv`, and a dataset
  ZIP (dataset + CSV + validation summary + README + 12 library images). The
  Full Benchmark PDF contains every task's seed, data, questions and reference
  answers.

## 2. Validation — every task passes the Independent Validator

A task reaches a model only if it passes two hard rules, checked by code
against the data before the image is drawn:

1. The question must be visible in the image.
2. The answer must be present in the image.

Otherwise the task is invalid and rejected. Reference answers are computed from
the data table by maths, never by an AI, and never by the model being tested.

**Measured batch validation.** The v30 Validator-only upgrade added an
independent re-derivation of every answer from the data model, tie and
duplicate-option checks, and image-level pixel/geometry checks, plus a
"Validate all 240 tasks" run. Its first run (v30) reported **221 passed /
19 rejected** — 8 highest-value ties and 11 duplicate options, listed by task
ID in the site. The v39 generator fix (unique values enforced in `makeData`,
option lists deduped in `buildQuestions`; seeds, task IDs, counts and the
validator untouched) re-validated to **240 passed / 0 rejected, 0 warnings**
— data 240/240, integrity 240/240, 780 questions. Verification method, stated
honestly: the page's own engine + validator were run verbatim in a Node
harness, which first reproduced the v30 baseline exactly (221/19) and then
240/0 after the fix. The image pixel checks were not reproduced in Node. The
v42 pass then ran "Validate all 240 tasks" in a real browser session:
**Tasks passed 240/240, rejected 0, data re-derivation 240/240, question &
option integrity 240/240, image (geometry + pixels) 240/240, 780 questions
re-derived and compared, 0 ambiguity warnings**, pills All (240) / Verified
(240) / Rejected (0), "Rejected tasks: none". Page wording stays
session-honest: a fresh visit still shows the validator as not yet run,
because that run is per-session. The validator code is unchanged in v48.

**v48 Node re-validation (6 December 2026, 11:52 UTC):** the page's own
`validateTaskData` was executed verbatim in Node v24.22.1 from the v48 single-file
export over all 240 benchmark tasks. Result: **passed 240, rejected 0,
warnings 0** — data re-derivation 240/240, question/option integrity 240/240.
By family: bar 60/60 (240 questions), line 60/60 (240), pie 60/60 (240),
traffic 60/60 (60). By difficulty: Easy 80/80, Medium 80/80, Hard 80/80
(260 questions each). Rejected IDs: none. Full tally in
`evidence/validation-summary.json` (and `.txt`); the generated benchmark is
`evidence/dataset.json` (240 tasks, 780 questions) with `evidence/questions.csv`
(781 lines). Scope, stated plainly: this Node run covers data re-derivation +
question/option integrity **only** — the image pixel/geometry checks
(`validateImage`) need browser canvas and were not reproduced in Node, so every
`rendered_image_pass` in `dataset.json` is null (`NOT_EVALUATED`), stated in each
record's `validation.notes`. The live-browser 240/240 run in the v42 pass
(5 Dec 2026, image checks included) remains the only live-browser validation
evidence. The validator code is unchanged between v42 and v48.

Validator limits, labelled on the site: no OCR, no pie-slice pixel counting;
bar pixel-height sampling ±10%/±8px; line path not traced; pie label-anchor
overlap not counted as a failure.

## 3. Checker — how scoring works

- Correct answer: **1.0**. Wrong answer: **0.0**. No half marks.
- Name / choice / count / colour / position: exact match.
- Numbers: pass within **±2% or ±1 unit** (stated Stage 5 rule for free-text
  model answers; on the demo page, clicked options are compared exactly).
- Percentages: same number logic on the computed share.
- Trend: direction only (last value vs first value).
- The Checker reads only the generation data model. The tested model never
  creates the answer key and is never asked to judge itself.

## 4. Real model results — Gemini (measured)

**Tests run: 20. Correct: 20 · Accuracy: 100%.** Run 5 December 2026 by Keshav
on the exported v29 file opened locally in the browser (outside Muse hosting,
whose CSP header blocks the Gemini call in the Muse card — see §7). Every entry
below is a live Gemini API reply, scored by the independent Checker against
generation ground truth. Simulated results are never logged. Evidence PDF:
`evidence/gemini-real-results.pdf` (downloaded from Model Battle, "Download real
results (PDF)").

All 20 questions were the same type — "Which category has the highest value
in this chart, and what is its value?" — on chart seeds 55 to 378 (step 17).
That is a real measured result, but a narrow one: it proves Gemini reads the
highest bar/category correctly on these charts; it does not yet measure
calculation, trend, share or spatial questions. **Do not quote 100% as a
general model score.**

**What is not yet measured (final build v48).** The site's Real-vs-Simulated panel
now leads with a per-type table: Highest **20/20 measured** (above);
Difference, Total, Share-Trend and Spatial are all **"Not yet tested"**. The
plan is 20 new real tests — 5 per type, across bar/line/pie — run by Keshav on
the exported final file opened locally (the Muse card blocks the Gemini call via
CSP; no key is available to Muse). No result for those types has been invented.
Until they are run, the total measured record stays 20 tests, all one type.

The 5-task diagnostic (fixed seeds 4101–4105) was run 5/5 by the user on 6
December 2026 on the pre-improvement build. The corrected 4101/4102 diagnostic
in the final build has not been run live yet.

| # | Date | Seed | Question | Model answer | Ground truth | Score |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 5 Dec 2026 | 55 | Highest category + value | Design — 90 students | Design — 90 students | 1.0 |
| 2 | 5 Dec 2026 | 72 | Highest category + value | macOS — 81 thousand downloads | macOS — 81 thousand downloads | 1.0 |
| 3 | 5 Dec 2026 | 89 | Highest category + value | Web Dev — 69 students | Web Dev — 69 students | 1.0 |
| 4 | 5 Dec 2026 | 106 | Highest category + value | Android — 87 thousand downloads | Android — 87 thousand downloads | 1.0 |
| 5 | 5 Dec 2026 | 123 | Highest category + value | Delhi — 94 thousand orders | Delhi — 94 thousand orders | 1.0 |
| 6 | 5 Dec 2026 | 140 | Highest category + value | Bengaluru — 93 thousand orders | Bengaluru — 93 thousand orders | 1.0 |
| 7 | 5 Dec 2026 | 157 | Highest category + value | Sports — 85 ₹ lakh | Sports — 85 ₹ lakh | 1.0 |
| 8 | 5 Dec 2026 | 174 | Highest category + value | Mumbai — 78 thousand orders | Mumbai — 78 thousand orders | 1.0 |
| 9 | 5 Dec 2026 | 191 | Highest category + value | Delhi — 92 thousand orders | Delhi — 92 thousand orders | 1.0 |
| 10 | 5 Dec 2026 | 208 | Highest category + value | Social Media — 82 thousand visits | Social Media — 82 thousand visits | 1.0 |
| 11 | 5 Dec 2026 | 225 | Highest category + value | West — 75 crore | West — 75 ₹ crore | 1.0 |
| 12 | 5 Dec 2026 | 242 | Highest category + value | South — 67 ₹ crore | South — 67 ₹ crore | 1.0 |
| 13 | 5 Dec 2026 | 259 | Highest category + value | South — 84 ₹ crore | South — 84 ₹ crore | 1.0 |
| 14 | 5 Dec 2026 | 276 | Highest category + value | Bengaluru — 74 thousand orders | Bengaluru — 74 thousand orders | 1.0 |
| 15 | 5 Dec 2026 | 293 | Highest category + value | Social Media — 81 thousand visits | Social Media — 81 thousand visits | 1.0 |
| 16 | 5 Dec 2026 | 310 | Highest category + value | Finance — 67 students | Finance — 67 students | 1.0 |
| 17 | 5 Dec 2026 | 327 | Highest category + value | Bengaluru — 70 thousand orders | Bengaluru — 70 thousand orders | 1.0 |
| 18 | 5 Dec 2026 | 344 | Highest category + value | Central — 83 crore | Central — 83 ₹ crore | 1.0 |
| 19 | 5 Dec 2026 | 361 | Highest category + value | Delhi — 93 thousand orders | Delhi — 93 thousand orders | 1.0 |
| 20 | 5 Dec 2026 | 378 | Highest category + value | West — 81 ₹ crore | West — 81 ₹ crore | 1.0 |

Model: `gemini-3.5-flash-lite` (Google Gemini API). Key entered only in the
browser settings box on the site, stored only in localStorage, never in this
repo. Note on units: in tests 11, 18 and 20 Gemini's reply omitted the ₹ sign
("75 crore" vs ground truth "75 ₹ crore") and the Checker still scored 1.0 —
the tolerant scorer matches the category and the number, so a missing currency
symbol does not fail a correct answer.

## 5. Simulated evaluation — clearly labelled, not measured

The Leaderboard and Findings Report on the site show **simulated evaluation**.
The simulated table now shows **ranked order only**, with every row clearly
labelled illustrative — the simulated percentages that used to be shown
(GPT-4o 91.2%, Claude 89.6% and the other model rows) were removed from the
site, so no simulated number can be quoted as a finding. They show the
reporting format only. Real findings come only from Section 4 above. The
simulated leaderboard is demoted into a labelled collapsible block, "Simulated
format demo — not measured results", and the Real-vs-Simulated panel with the
per-type table sits above it. The simulated Gemini 3.5 Flash Lite row (82.7%)
was deleted entirely from that demo table, so no simulated score can be
mistaken for the live-tested model's result — the demo table now deliberately
has no row for the live-tested model.

## 6. Failure modes observed (demo / Error Lab)

These are the four error types the site demonstrates with examples; they are
failure-mode categories, not measured rates until Section 4 has data:

- **Hallucination** — naming a category that is not in the chart.
- **Colour confusion** — mixing up legend colours.
- **Scale-trap misreading** — reading a bar wrong when the axis does not
  start at 0.
- **Trend reversal** — calling a rising line falling because of one small dip.

In the final build each Error Lab example is generated from a fixed seed, the
wrong answer is derived from the actual chart data (not written in advance as
a fixed string), and the verdict is computed live by the independent Checker —
no hardcoded verdicts remain. Expected pattern to confirm with real runs:
trend questions easiest; close comparisons and scale traps hardest. That
expectation is a hypothesis until measured.

## 7. Live verification of the site (v48, 6 Dec 2026)

Full live check (v28, 4 Dec 2026), desktop + mobile, zero console errors: Pipeline 5 stages,
Explainer VERIFIED report, Generator, Graph Levels L1–L4 (each answered, unlocks
checked), Library, Compare / Search Inside / No-Label, Photo Lab, Quiz, Battle,
Error Lab, Leaderboard, Validation Checker PASS, all 5 PDF downloads, Low Vision
ON (screenshots 5–10 s apart byte-identical, no vibration) and OFF (animation
returns), mobile menu + sticky CTA. Q1 fix applied as live v29 (5 Dec 2026):
180/180 chart Q1s now show exactly 4 distinct options, 0 duplicates, 0 missing
correct answers, 0/780 reference answers changed, 240 tasks / 780 questions
unchanged; live Generator check (5× New chart) passed with zero console errors.
Real Gemini API call: **tested 5 Dec 2026 — 20 tests, 20 correct, 100%**
(§4 above), on the exported v29 file opened locally, because the Muse-hosted
card blocks the Gemini call via a CSP header (no CSP in the site's own code).
No real call has been run from inside the Muse card itself.

> Validator note: the Validator-only upgrade landed as v30 (independent
> re-derivation, tie/duplicate checks, image-level checks, "Validate all 240
> tasks" run) and the generator fix landed as v39, re-validating 240/240
> (see §2). The 240/0 result was reproduced with the page's own engine +
> validator in a Node harness, and the v42 pass then confirmed it with a
> live-browser "Validate all 240 tasks" run (240/240 passed, 0 rejected,
> 780 questions, 0 ambiguity warnings). Later passes added: Pipeline
> family/difficulty/seed controls, the 5-task diagnostic, Error Lab fixes,
> Judge View, and the v48 audit fixes (unique pipeline task IDs, diagnostic
> log refresh, Regenerate wording, accessibility fixes). The validator code
> itself is unchanged in v48. All 21 inline scripts pass node --check.

**Final build v48 verification (6 Dec 2026).** Harness audit of the exact
final build: HTTP 200, desktop 1440px settled in 1471 ms, mobile 390px settled
in 733 ms, 0 console errors, 0 console warnings, 5 images / 0 broken, 0 failed
requests, 0 external requests, 0px mobile overflow, verdict pass. The builder
also ran the full pipeline live on the final build: all five stages completed,
validator PASS, Stage 5 correctly "Not evaluated" with no key. The four v48
audit fixes were verified in source and in the rendered page: unique pipeline
task IDs, the Model Battle log refreshing after a diagnostic run with no
duplicate rows, the Regenerate wording, and the accessibility fixes
(aria-labels, 44px mobile close button, task-card markup).

**Not yet verified on v48:** the 20 broader real Gemini tests (§4); a
diagnostic run with a real key (confirming the Model Battle log refreshes
in-session with no duplicates); Pipeline PDF generation; fixed-seed
repeatability clicks; a byte-level diff against the pre-fix source; and a
360px visual check. The harness telemetry still counts 10 small mobile
targets / blocking defects with no element names — an open item, not a
confirmed defect. The submitted site is the `index.html` in this repository.

## 8. Limitations (honest)

- Only one frontier model is really testable live (Gemini, via the user's key).
  Other battle cards are simulated.
- No server-side run: the whole pipeline runs in the browser from one HTML file.
- Photo Lab is a side tool with pixel measurement, not object recognition, and is
  not part of the benchmark.
- The decorative globe (Canvas 2D) is decorative only.
- The real Gemini test log lives in per-browser localStorage: a fresh browser
  shows 0 real tests until tests are run there, and the log is lost on reload
  unless the real-results PDF is downloaded first.
- The public share link still serves an older pre-v22 version; judges must use
  the `index.html` in this repository, not any hosted link.
- Broader per-type real Gemini tests (difference, total, share-trend, spatial)
  are still pending — see §4. Until they are run, the measured record stays
  20 tests, all one question type.
- The corrected 4101/4102 diagnostic has not been run live yet — see §4.
