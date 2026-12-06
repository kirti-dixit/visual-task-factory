# v30 batch validation — independent Node reproduction

**Date:** 5 December 2026
**Source:** saved v30 snapshot `~/workspace/space-versions/visual-task-factory/v30/tree/index.html`
**Source MD5:** `3c15100a809c04d79e52e6e74f180bf9` — byte-identical to the live file
`~/workspace/ts-spaces/visual-task-factory/index.html` (verified before the run).
**demo01 MD5 (read-only check):** `5d1c83946a414f60b6c670a7b0da2dee` — unchanged.
**Nothing was modified.** This was a strictly testing run: no code, website,
benchmark, question, answer or demo01 change.

## Reconciliation — fresh re-run (5 December 2026, 09:08 UTC / 14:38 IST)

This file and the companion `v30-validation-reproduction.json` were both
regenerated from **one fresh run** of the page's own validator code, executed
in Node from the v30 source above (run twice; both outputs byte-identical).
Every number in this file is derived from that run's per-task records — no
total was hand-typed, and the JSON and this file cannot drift apart because
this file was generated from the same JSON object.

Mismatches found when the previous MD and JSON were diffed field by field,
and fixed in this regeneration (the underlying results did not change — the
fresh run reproduced the previous totals exactly: 221 passed, 19 rejected,
data 232/240, integrity 229/240, image geometry 240/240, 780 questions,
16 warnings; the previous JSON's counts, task-ID lists and per-task records
were already identical to the fresh run, 0 differences):

1. **Key-name drift in §4.** The old §4 JSON block used the page's
   `window.vtfValidationResults` keys (`passed`, `rejected`, `imgPassed`),
   while the JSON file used reproduction keys (`passed_with_geometry_image`,
   `imgGeometryPassed`, …), so the two files could not be matched field by
   field. §4 now shows the page-equivalent object (same keys as the page
   stores) plus the separate ID lists, and the JSON now carries that same
   object under `windowVtfValidationResults` — the two files agree exactly.
2. **§4 overstated "exactly".** The old §4 claimed its block was exactly
   what the page stores, but the page's object has no `dataFailIds` /
   `integrityFailIds` / `imageGeometryFailIds` fields, and its `imgPassed`
   includes pixel checks while this reproduction's is geometry-only. The
   block now shows only the page's keys, with the geometry-only scope
   labelled separately, and the ID lists are shown as reproduction data.
3. **Option lists had no JSON counterpart.** The old JSON's per-task records
   contained no `questions` field, so the 11 integrity option lists in §3
   could not be checked against the JSON at all. Every per-task record in
   the JSON now carries its `questions` (type, text, options, answer) from
   the same run, so every option list in §3 is verifiable in the JSON.
4. **§5 option order was ambiguous.** The bench-3 detail quoted the
   pre-shuffle construction order of the options ([44, 54, 34, 34] and
   [43%, 10%, 50%, 10%]) without saying so, while §3 shows the displayed
   (shuffled) order ([34, 34, 54, 44] and [43%, 50%, 10%, 10%]). §5 now
   labels the construction order explicitly and states the displayed order.
5. **No run timestamp.** The previous file gave only a date. The fresh run
   is now timestamped (09:08 UTC / 14:38 IST, 5 December 2026) in the header
   of this file and in the JSON `run` field.

## Method (how to re-run it)

The page's own engine + validator functions were extracted **verbatim** from
`index.html` by brace-matching extraction (no hand re-typing, no edits):
`mulberry32`, `PALETTE`, `THEMES`, `MONTHS`, `makeData`, `totals`, `maxI`,
`minI`, `fmt`, `makeTraffic`, `shuffle`, `buildQuestions`, `libTaskData`,
`libQuestion`, `benchTask`, `catsInText`, `deriveExpected`,
`validateTaskData`, plus the draw functions (`setupCtx`, `drawBar`,
`drawLine`, `drawPie`, `drawTraffic`, `drawByType`, `barBoxes`, `shade`,
`growFactor`, `GROWP`) for the geometry run. They were executed in Node
(v24.22.1) over the exact benchmark scheme: 240 tasks, families
bar/line/pie/traffic cycling, difficulties Easy/Medium/Hard cycling, seeds
`3000 + i*13`, count 4/5/7 by difficulty, Hard values on Hard.
`validateTaskData` ran exactly as written in the page; counts were aggregated
exactly as the page's `renderResults` does (`filter().length`).

**What was executed for real vs stubbed/skipped:**

- **Data + integrity checks — EXECUTED FOR REAL.** `validateTaskData` is
  pure arithmetic on seeded data (`mulberry32` PRNG). Every one of the 780
  questions was re-derived and compared. Nothing here was stubbed.
- **Image geometry checks — EXECUTED FOR REAL (geometry only).** Each task
  was re-rendered offscreen with a fake 2D context (a no-op context that
  records nothing and rasterizes nothing; the draw functions still compute
  and store `cv._geom` / traffic boxes from the data). The geometry portions
  of `validateImage` were then checked: geometry-box count vs data items,
  boxes inside the canvas, bar/point-box overlap, tallest drawn bar / highest
  drawn point vs the data maximum, traffic car-box count and bounds.
- **Image pixel checks — NOT RUN in Node.** This environment has no canvas
  rasterizer (no `canvas` npm module, no headless browser available to this
  agent). `getImageData` throws here, so the following parts of
  `validateImage` could **not** be reproduced: blank-canvas comparison
  against a background-only reference render, bar pixel-height sampling
  (±10%/±8px), value-label pixel sampling, line marker/label pixel sampling,
  pie slice-colour / legend pixel sampling, traffic lamp / pedestrian / bus
  pixel-colour sampling. These are labelled `imgPixelChecks: "NOT RUN"` in
  the JSON below. The v30 delivery's live-browser probe reported image
  240/240 including pixels; that pixel verdict is **not** reproduced here and
  is not claimed here.
- **Determinism:** the whole run was executed twice; the two output files
  were byte-identical (same MD5). The results are reproducible in Node.

## 1. Final counts

| Check | Result |
| --- | --- |
| Tasks | 240 |
| Tasks passed (data + integrity + image geometry) | **221 / 240** |
| Tasks rejected | **19 / 240** |
| Data re-derivation passed | **232 / 240** (8 failed) |
| Question & option integrity passed | **229 / 240** (11 failed) |
| Image geometry passed | **240 / 240** (0 failed) |
| Image pixel checks | **NOT RUN in Node** (no rasterizer; see Method) |
| Questions re-derived and compared | **780** |
| Ambiguity warnings (lowest-value ties; no answer affected) | **16** |

**Verdict: 221 passed / 19 rejected REPRODUCES exactly** — the same numbers
the v30 delivery claimed (221/240, 19 rejected, data 232/240, integrity
229/240, questions 780, warnings 16).

## 2. Separate task-ID lists

**Data failures (8):**
`vtf-bench-2, vtf-bench-26, vtf-bench-37, vtf-bench-81, vtf-bench-126, vtf-bench-146, vtf-bench-170, vtf-bench-189`

**Integrity failures (11):**
`vtf-bench-1, vtf-bench-3, vtf-bench-46, vtf-bench-67, vtf-bench-90, vtf-bench-91, vtf-bench-99, vtf-bench-109, vtf-bench-118, vtf-bench-119, vtf-bench-183`

**Image geometry failures (0):** none.

**Overlap between the data and integrity sets: none (0 tasks).**
Union = 8 + 11 + 0 = 19 rejected; 240 − 19 = 221 passed. This is the
reconciliation (see §5).

**Rejected by family / difficulty:** bar 5, line 8, pie 6, traffic 0;
Easy 10, Medium 4, Hard 5. No traffic task is rejected (traffic is exempt
from the max-tie check and has a single question).

## 3. Every rejected task — exact failure strings

Failure strings are quoted verbatim as produced by `validateTaskData`
(`dataFails` / `qoFails`). Option lists are the exact `buildQuestions`
output for the failing question(s), in displayed (shuffled) order — the
same lists are in the JSON `questions` field of each task's record.

### Data failures — all 8 are highest-value ties (no other data-failure kind occurred)

No re-derivation mismatch and no parse failure occurred in this run. The
earlier hypothesis that some data failures might be flat-trend mismatches
(`buildQuestions` says "Going down" when last ≤ first, `deriveExpected`
says "Perfectly flat" when last == first) is **not** what happened: all 8
are ties for the highest value. (`deriveExpected` re-derived every other
answer correctly, including all Trend answers.)

| Task | Family / Difficulty / Seed | Tied categories (max value) | Full data (cats → vals) |
| --- | --- | --- | --- |
| vtf-bench-2 | line / Easy / 3013 | Jun, Jul (67) | Jan 63, Feb 63, Mar 61, Apr 57, May 64, Jun 67, Jul 67 |
| vtf-bench-26 | line / Easy / 3325 | Mar, Apr, Jun (54) | Jan 44, Feb 49, Mar 54, Apr 54, May 49, Jun 54, Jul 50 |
| vtf-bench-37 | bar / Easy / 3468 | Data Science, Marketing (50) | Data Science 50, Web Dev 47, Design 28, Marketing 50 |
| vtf-bench-81 | bar / Hard / 4040 | Social Media, Email (76) | Organic Search 67, Social Media 76, Direct 72, Email 76, Ads 65, Referral 75, Partners 61 |
| vtf-bench-126 | line / Medium / 4625 | Feb, Aug (31) | Jan 29, Feb 31, Mar 26, Apr 26, May 26, Jun 26, Jul 27, Aug 31 |
| vtf-bench-146 | line / Easy / 4885 | Jun, Jul (65) | Jan 55, Feb 53, Mar 49, Apr 49, May 58, Jun 65, Jul 65 |
| vtf-bench-170 | line / Easy / 5197 | May, Jul (69) | Jan 46, Feb 51, Mar 60, Apr 66, May 69, Jun 68, Jul 69 |
| vtf-bench-189 | bar / Hard / 5444 | Social Media, Ads (71) | Organic Search 60, Social Media 71, Direct 57, Email 65, Ads 71, Referral 59, Partners 68 |

Exact failure string for each (all identical in form):
> "Ambiguous — N categories tie for the highest value (V), so the
> highest-value question has more than one correct answer"
> (N = 2, except bench-26 where N = 3.)

### Integrity failures — all 11 are duplicate options (no other integrity-failure kind occurred)

No missing reference answer, no fewer-than-2-options, and no
non-category answer occurred. Every duplicate is in Q2 (difference) or
Q4 (share): 7 failure strings on Q2 and 5 on Q4, across the 11 tasks
(bench-3 contributes one of each). Mechanisms, verified from the exact option lists:

- **Q2, mechanism A — `diff + 10` equals the compared value** (`vals[j]`):
  bench-vtf-bench-46, bench-vtf-bench-109, bench-vtf-bench-118.
- **Q2, mechanism B — `max(1, diff − 10)` equals the compared value:**
  bench-vtf-bench-3 (`diff − 10 = 34 = vals[Delhi]`).
- **Q2, mechanism C — `diff = 1`, so `max(1, diff − 10) = 1` equals the
  difference itself:** bench-vtf-bench-1, bench-vtf-bench-90, bench-vtf-bench-119.
- **Q4, mechanism D — the minimum share rounds to 10%, colliding with the
  literal `"10%"` option:** bench-vtf-bench-3, bench-vtf-bench-67, bench-vtf-bench-91, bench-vtf-bench-99, bench-vtf-bench-183.

| Task | Family / Difficulty / Seed | Exact failure string(s) | Failing question — full option list (answer in bold) |
| --- | --- | --- | --- |
| vtf-bench-1 | bar / Easy / 3000 | Q2 (Calculation): duplicate option(s) — 1 ₹ crore | Q2 "How much higher is East than North?" — opts: 63 ₹ crore, 11 ₹ crore, **1 ₹ crore**, **1 ₹ crore** |
| vtf-bench-3 | pie / Easy / 3026 | Q2 (Calculation): duplicate option(s) — 34 thousand orders; Q4 (Counting / Share): duplicate option(s) — 10% | Q2 "How much higher is Bengaluru than Delhi?" — opts: 34 thousand orders, 34 thousand orders, 54 thousand orders, **44 thousand orders**. Q4 "What share of the total does Bengaluru hold?" — opts: **43%**, 50%, 10%, 10% |
| vtf-bench-46 | line / Hard / 3585 | Q2 (Calculation): duplicate option(s) — 27 thousand orders | Q2 "How much higher is Sep than Jan?" — opts: **17 thousand orders**, 7 thousand orders, 27 thousand orders, 27 thousand orders |
| vtf-bench-67 | pie / Medium / 3858 | Q4 (Counting / Share): duplicate option(s) — 10% | Q4 "What share of the total does Social Media hold?" — opts: 10%, **33%**, 10%, 50% |
| vtf-bench-90 | line / Medium / 4157 | Q2 (Calculation): duplicate option(s) — 1 ₹ lakh | Q2 "How much higher is Aug than Jan?" — opts: **1 ₹ lakh**, 11 ₹ lakh, **1 ₹ lakh**, 39 ₹ lakh |
| vtf-bench-91 | pie / Medium / 4170 | Q4 (Counting / Share): duplicate option(s) — 10% | Q4 "What share of the total does Android hold?" — opts: 10%, 50%, 10%, **34%** |
| vtf-bench-99 | pie / Easy / 4274 | Q4 (Counting / Share): duplicate option(s) — 10% | Q4 "What share of the total does Data Science hold?" — opts: 50%, 10%, **31%**, 10% |
| vtf-bench-109 | bar / Easy / 4404 | Q2 (Calculation): duplicate option(s) — 50 thousand orders | Q2 "How much higher is Mumbai than Delhi?" — opts: **40 thousand orders**, 30 thousand orders, 50 thousand orders, 50 thousand orders |
| vtf-bench-118 | line / Hard / 4521 | Q2 (Calculation): duplicate option(s) — 45 thousand downloads | Q2 "How much higher is Oct than Jan?" — opts: **35 thousand downloads**, 45 thousand downloads, 45 thousand downloads, 25 thousand downloads |
| vtf-bench-119 | pie / Hard / 4534 | Q2 (Calculation): duplicate option(s) — 1 ₹ crore | Q2 "How much higher is Islands than North?" — opts: 11 ₹ crore, **1 ₹ crore**, 73 ₹ crore, **1 ₹ crore** |
| vtf-bench-183 | pie / Easy / 5366 | Q4 (Counting / Share): duplicate option(s) — 10% | Q4 "What share of the total does Data Science hold?" — opts: 50%, 10%, **41%**, 10% |

Note: in every duplicate case the reference answer itself is present and
correct — the defect is a duplicated wrong option, not a wrong answer.

### Lowest-value tie warnings (16 total — flagged, no answer affected)

3 warnings sit on rejected tasks (bench-119 (2 at 57); bench-126 (4 at 26); bench-146 (2 at 49)). The other 13 sit on tasks that passed:
bench-6 (2 at 55), bench-10 (2 at 67), bench-23 (2 at 59), bench-29 (2 at 27), bench-83 (2 at 56), bench-138 (2 at 55), bench-165 (2 at 57), bench-179 (2 at 56), bench-191 (2 at 56), bench-202 (2 at 53), bench-213 (3 at 57), bench-214 (2 at 67), bench-218 (2 at 44).

## 4. Full `window.vtfValidationResults` equivalent (JSON)

The object below uses exactly the keys the page's `renderResults` stores in
`window.vtfValidationResults` (see §4 note), recomputed here in Node from the
same run. It is also in the JSON file under `windowVtfValidationResults`, so
the two files agree field for field. One labelled difference: `imgPassed`
here is the **geometry-only** image result (240/240); the page's live run
also includes pixel checks, which were NOT RUN in Node.

```json
{
  "tasks": 240,
  "passed": 221,
  "rejected": 19,
  "dataPassed": 232,
  "qoPassed": 229,
  "imgPassed": 240,
  "questions": 780,
  "warnings": 16,
  "rejectedIds": [
    "vtf-bench-1",
    "vtf-bench-2",
    "vtf-bench-3",
    "vtf-bench-26",
    "vtf-bench-37",
    "vtf-bench-46",
    "vtf-bench-67",
    "vtf-bench-81",
    "vtf-bench-90",
    "vtf-bench-91",
    "vtf-bench-99",
    "vtf-bench-109",
    "vtf-bench-118",
    "vtf-bench-119",
    "vtf-bench-126",
    "vtf-bench-146",
    "vtf-bench-170",
    "vtf-bench-183",
    "vtf-bench-189"
  ]
}
```

Separate ID lists (reproduction data — the page's object has no such fields):

```json
{
  "dataFailIds": [
    "vtf-bench-2",
    "vtf-bench-26",
    "vtf-bench-37",
    "vtf-bench-81",
    "vtf-bench-126",
    "vtf-bench-146",
    "vtf-bench-170",
    "vtf-bench-189"
  ],
  "integrityFailIds": [
    "vtf-bench-1",
    "vtf-bench-3",
    "vtf-bench-46",
    "vtf-bench-67",
    "vtf-bench-90",
    "vtf-bench-91",
    "vtf-bench-99",
    "vtf-bench-109",
    "vtf-bench-118",
    "vtf-bench-119",
    "vtf-bench-183"
  ],
  "imageGeometryFailIds": []
}
```

The complete per-task record for all 240 tasks (pass/fail per bucket,
every failure string, every warning, the underlying data model, and every
question with its options and reference answer) is in the companion file
`v30-validation-reproduction.json` in the same folder.

## 5. vtf-bench-3 — full detail and the contradiction, settled

- **Identity:** pie / Easy / seed 3026. Theme "Delivery Orders by City",
  unit "thousand orders". Categories and values: Delhi 34, Mumbai 50, Bengaluru 78, Pune 19. Total 181. Maximum: Bengaluru 78 (share 43%).
- **Data bucket: PASS.** `dataFails` is empty. No tie for the highest
  value (78 is unique), and every answer re-derived correctly (Q1
  Bengaluru, Q2 44 thousand orders, Q3 181 thousand orders, Q4 43%).
- **Integrity bucket: FAIL — with TWO failure strings, both in this one bucket:**
  1. `Q2 (Calculation): duplicate option(s) — 34 thousand orders` —
     Q2 asks "How much higher is Bengaluru than Delhi?". The options are built, before shuffling, as
     [diff, diff+10, max(1, diff−10), vals[j]] = [44 thousand orders, 54 thousand orders, 34 thousand orders, 34 thousand orders]:
     `diff − 10 = 44 − 10 = 34`, which equals Delhi's own
     value 34, so "34 thousand orders" appears twice. The
     displayed (shuffled) order is [34 thousand orders, 34 thousand orders, 54 thousand orders, 44 thousand orders].
  2. `Q4 (Counting / Share): duplicate option(s) — 10%` — Q4 asks
     "What share of the total does Bengaluru hold?". The options are built, before shuffling, as
     [max share, min share, "50%", "10%"] = [43%, 10%, 50%, 10%]:
     the minimum share is Pune's 19/181 = 10.50%, which rounds to 10%,
     colliding with the literal "10%" option. The displayed (shuffled)
     order is [43%, 50%, 10%, 10%].
- **Image geometry bucket: PASS.** No geometry failure.
- **Verdict on the contradiction:** the v30 delivery's wording that
  bench-3 "has both defects" is true only if "both" means **both kinds of
  duplicate-option defect (Q2 and Q4), both inside the integrity bucket**.
  Bench-3 does **not** have a data failure, so it does **not** sit in both
  buckets. The counts reconcile exactly: data-fail set (8) and
  integrity-fail set (11) are **disjoint**, their union is 19, and
  240 − 19 = 221 passed. **No count is off by one.** The earlier
  inspection's alternative reading (a count error of one) is ruled out by
  this run.

## 6. What remains unimplemented / not reproduced

- **Image pixel checks — not reproduced in Node** (no rasterizer; see
  Method). The v30 delivery's live probe reported image 240/240 including
  pixels, but no captured run output of that probe exists in the evidence
  available here, so the pixel verdict is taken on the delivery's word,
  not verified by this reproduction. Geometry (the deterministic part of
  the image bucket) reproduces at 240/240.
- **The 19 defects themselves are not fixed** — fixing them would require
  editing the Generator / question builder (re-rolling tied maxima,
  de-duplicating Q2/Q4 options), which was explicitly forbidden for this
  testing task. They are reported here, not repaired.
- **No hard-coded counts:** a grep of the v30 `index.html` found no
  `221`, `232` or `229` literal anywhere in the file (the only "232"
  match is the colour `#232b3a`). All counts in this file come from the
  run output above, computed live from the seeds.
- **Exports still assert validation unconditionally** (noted, not changed):
  the benchmark/dataset PDF exports and the Sample Task Library heading
  still write "Validated independently: yes" / "Every card below passed
  the Independent Validator" for every task, including these 19 rejected
  ones. That claim is not part of the validator's computed results and
  was outside this testing task's scope.
