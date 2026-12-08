# Visual Task Factory — Innodata AI Hackathon, Track 2

**Team PixelProof** — Team Leader: Kirti Dixit · Member: Keshav Choudhary

**Track 2: Visual Problem & Model Evaluation (Visual Task Factory)**
**Build: v48** — built 6 December 2026, 11:27 UTC. `index.html` is a single
self-contained file (3,159,509 bytes, MD5 `562e280e7edb3534193e296df06304b7`).
Open it in any modern browser — no server, no build step, no install.

A reusable pipeline that tests whether AI models really see charts. Code generates
synthetic business charts, writes the questions, and computes the verified reference
answers from the data *before* the image is drawn — so the correct answer is known
before any model is tested. An independent code Checker then scores model answers,
so right and wrong are clearly separated.

> **For judges:** Try the live deployed application here: Visual Task Factory — Live Demo. The application is hosted on >GitHub Pages. The complete source code, documentation, methodology and supporting evidence are available in this >repository.

## The problem

If an AI reads a chart wrong — tallest bar, total, trend — a business takes a wrong
decision: wrong stock, wrong sales plan. Frontier multimodal models are used for
exactly this kind of visual reading, but there was no easy way to test, at scale,
which visual capabilities they actually have and where they fail.

## How the factory works (5 stages)

1. **Image Generator** — seeded code draws synthetic charts: bar, line, pie, donut,
   area, scatter, radar, histogram, combo, and traffic scenes. Same seed always
   regenerates the exact same chart.
2. **Question Generator** — templates write questions: comparison, counting, trend,
   total, share, spatial position, and scale-trap questions.
3. **Ground Truth Engine** — the reference answer is computed from the data table
   by maths, never by an AI.
4. **Independent Validator** — a task is valid only if the question is visible in
   the image and the answer is present in the image. Otherwise it is rejected.
5. **Model Evaluator (Checker)** — plain code compares the model's answer with the
   locked answer key: 1.0 correct, 0.0 wrong, no half marks. Names use exact match;
   numbers pass within ±2% or ±1 unit; trends match direction only.

The Tester (the model) never creates the answer key, never sees it, and is never
asked to judge itself.

## What is in this build (v48)

- **Pipeline** — run the full 5-stage pipeline on one task, with family,
  difficulty and seed controls (Auto = random). A fixed family, difficulty and
  seed reproduce the identical task; Regenerate repeats the same task when
  fixed settings are selected. Every pipeline task gets a unique ID
  (`vtf-pipe-<family>-<difficulty>-<seed>`).
- **Generator and Graph Levels L1–L4** — generate seeded charts and answer
  progressively harder chart-reading questions, from Easy (L1) to Expert (L4).
- **12-task Library and Quiz** — a browsable task library with validator
  badges and a quiz mode.
- **Model Battle and Real Gemini Tester** — simulated battle cards (clearly
  labelled SIMULATED) plus a real test against `gemini-3.5-flash-lite`,
  including a 5-task diagnostic with fixed seeds 4101–4105.
- **Error Lab** — four demonstrated failure modes (hallucination, colour
  confusion, scale-trap misreading, trend reversal), each with the wrong
  answer derived from the actual chart data and the verdict computed live by
  the independent Checker.
- **Validation Checker** — run "Validate all 240 tasks" in the browser, with
  filter pills, plain-English rejection reasons, and a "Last successful
  validation in this browser" timestamp.
- **Judge View** — a summary panel for judges (problem, architecture, key
  capabilities, live validation evidence, scoring, limitations).
- **Low Vision mode** and keyboard support.
- **Side tools, not part of the benchmark:** Compare, Search Inside, No-Label
  mode and Photo Lab.

## Benchmark

**240 tasks, 780 questions** — 60 tasks per family (bar, line, pie, traffic),
80 per difficulty. Every task carries its seed, full data, all questions and
reference answers. Regenerating from the seed reproduces the exact same task.
See `evaluation_results.md` for the full summary.

## How to run it

No server, no build step, no install.

1. Open `index.html` in any modern browser (desktop or phone).
2. Hero → Challenge Brief → Pipeline → Explainer → Generator → Test the Models.
3. **Pipeline:** pick a family, difficulty and seed (Auto = random) and press
   **Run Full Pipeline** to watch all five stages on one task, or press
   **Regenerate** to run it again with these settings.
4. **Generator:** press **Describe This Image** for a verified report,
   **New chart** to generate a fresh seeded chart, or try Graph Levels
   L1 (Easy) to L4 (Expert).
5. **Validation:** press **Validate all 240 tasks** in the Validation Checker.
   A task passes only if the question is visible in the image and the answer
   is present in the image; anything else is rejected with a plain-English
   reason. A fresh browser shows the validator as not yet run until you run it.
6. **Model Battle:** run the Real Gemini test (see below) or use the simulated
   battle cards, which are clearly labelled SIMULATED.

## Real model test (Gemini)

Model Battle has a Real Gemini Tester using `gemini-3.5-flash-lite`. Enter your
own Gemini API key in the settings box on the site: the key is saved only in
your browser's localStorage and is sent only to Google's Gemini API for the test.
**Never put an API key in this repo, in the code, or in chat.** With no key, or
if the API call fails, the card honestly shows SIMULATED instead of a fake score.
Every REAL test is logged in the session log with running accuracy, and the
results can be downloaded as a PDF for measured findings evidence.

Real Gemini runs are supported on both the deployed GitHub Pages website and the locally opened application. Users must provide their own Gemini API key in the settings box under Model Battle → Real Gemini Tester. The key is stored in the user's browser localStorage and used to communicate with Google's Gemini API. No API keys are included in this repository. API usage may incur charges depending on Google's pricing and usage.

## Exports

All exports are generated on demand in the browser — nothing is fetched from
a server:

- **Pipeline PDF** — the pipeline run's task, data, questions, ground truth,
  validation result and model result.
- **Findings Report PDF** — the full findings report, including the real
  per-type results table and the labelled simulated demo.
- **Real Gemini Results PDF** — the logged real-test results, downloadable
  from Model Battle before the browser is closed.
- **dataset.json** — the full 240-task benchmark (data, questions, reference
  answers, validator results per task).
- **questions.csv** — all 780 questions with their reference answers.
- **Dataset ZIP** — dataset.json, questions.csv, a validation summary, a
  README and 12 rendered library images. Note: the `evidence/dataset.zip`
  included in this repository is a Node-generated copy of the same bundle
  (the page's own engine, validator and ZIP writer, run from the v48 build);
  it omits the 12 library images because those need browser canvas rendering
  — see `evidence/validation-summary.json` for the exact scope.

## Honest labels — read before judging

- Real Gemini tests run so far: **20, 20 correct, 100%** (5 Dec 2026,
  gemini-3.5-flash-lite, seeds 55–378, all highest-category questions — see
  `evaluation_results.md` §4 and `evidence/gemini-real-results.pdf`).
  **This must not be quoted as a general model score.** Every one of the 20
  questions was the same type — "Which category has the highest value, and
  what is its value?" Difference, total, share-trend and spatial questions
  are **not yet tested**. The Findings panel on the site updates live from
  the session log.
- Batch validation: **240/240 tasks pass** the Independent Validator (v30 run:
  221/240, 19 rejected — 8 ties, 11 duplicate options; v39 generator fix
  re-validated to 240/0 in a Node harness with the page's own engine, and a
  live-browser run in the v42 pass confirmed 240/240 passed, 0 rejected, 780
  questions re-derived, 0 ambiguity warnings (that run additionally checked image geometry 240/240) — see `evaluation_results.md`
  §2). The validator code is unchanged in v48. Benchmark scope is 240 tasks /
  780 questions.
- The Leaderboard and Findings numbers on the site are **simulated evaluation**,
  labelled as such and demoted into a collapsible "Simulated format demo —
  not measured results" block. The table now shows ranked order only, with
  every row clearly labelled illustrative — the simulated percentages were
  removed, and the simulated Gemini 3.5 Flash Lite row was deleted entirely,
  so the demo table deliberately has no row for the live-tested model. They
  show the reporting format, not measured model scores.
- Photo Lab is a side tool, tagged "Not Part of the Benchmark". The 3D globe
  is decorative only.
- In the demo, the human plays the Tester role; in a real run the model answers.

## Research that shaped this

ChartQA (chart questions needing visual + logical reasoning), CLEVR (compositional
visual reasoning), VQA v2 (visual question answering). Full citations are in
`docs/methodology.md`. Judging weights follow the Track 2 explainer session:
25% working implementation & repeatability, 25% validity & validation evidence,
20% meaningful variation, 15% original approach & engineering judgement, 15%
practical impact & communication.

## Files

- `index.html` — the whole factory (v48 single-file export, 3,159,509 bytes,
  MD5 `562e280e7edb3534193e296df06304b7`; build ID
  `55a79778-bd7f-432f-bc34-a1c9bca2a608`, built 6 December 2026, 11:27 UTC)
- `README.md` — this file
- `evaluation_results.md` — benchmark composition, validation, and results
- `docs/prototype-brief.md` — the prototype brief
- `docs/tech-stack.md` — the technology stack
- `docs/methodology.md` — research contribution, methodology, validation
  approach and references
- `evidence/` — generated and existing evidence:
  - `dataset.json` (769,099 bytes, MD5 `f7c594659bf17054ef5c7c319029c192`) —
    the full 240-task benchmark, generated from the v48 build
  - `questions.csv` (204,362 bytes, MD5 `a368fa75f06901a6b64c8313e50701dd`) —
    all 780 questions, generated from the v48 build
  - `dataset.zip` (979,728 bytes, MD5 `65efc034c11fcb52279a03fde0628f57`) —
    dataset + CSV + validation summary + README (no library images — see
    the Exports note above)
  - `validation-summary.json` / `validation-summary.txt` — the v48 Node
    re-validation tally (240 passed / 0 rejected, data + integrity only)
  - `gemini-real-results.pdf` (21,576 bytes) — the 20 real Gemini tests,
    20 correct, 5 Dec 2026 (highest-category questions only)
  - `v30-validation-reproduction.json` / `.md` — the v30 221/240 baseline
    and its fix record

## Tech stack

HTML, CSS, vanilla JavaScript (single-file app). Canvas-rendered synthetic charts
with seeded generation. Canvas 2D decorative globe. Ground-truth engine and
Checker in plain JavaScript. PDF exports via jsPDF with a built-in fallback PDF
writer. Google Gemini API (`gemini-3.5-flash-lite`) for the optional live probe.
See `docs/tech-stack.md` for the full stack and the reasons behind each choice.

## Team & Contributions
**Team PixelProof**
- **Kirti Dixit** — Team Leader and Co-developer
- **Keshav Choudhary** — Co-developer

Both team members collaboratively designed, developed, tested and documented the Visual Task Factory v48 prototype. The submitted project represents their joint work.
