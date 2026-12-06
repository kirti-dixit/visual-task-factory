# Visual Task Factory — Prototype Brief

**Team PixelProof** — Team Leader: Kirti Dixit · Member: Keshav Choudhary
**Track 2: Visual Problem & Model Evaluation (Visual Task Factory)**
**Build v48** · Innodata AI Hackathon · Submission deadline 6 December 2026, 11:55 PM IST

## The problem

AI models are now used to read charts in real products — sales dashboards, finance
reports, operations screens. When a model misreads a chart — the tallest bar, a
total, a trend — the business takes a wrong decision: wrong stock, wrong sales
plan, wrong forecast. Yet there was no easy, trustworthy way to test, at scale,
which visual capabilities a frontier model actually has and where it fails.
Existing chart benchmarks are fixed sets of questions; they cannot generate fresh
tasks, and their answers are often produced by another AI, so a wrong answer key
can look like a model failure. What was missing was a factory: a reusable pipeline
that generates new tasks on demand, with answers known to be correct before any
model is tested.

## The solution

Visual Task Factory is that pipeline. Code generates synthetic business charts
(bar, line, pie, traffic) from a seed, writes the questions, and computes the
verified reference answers from the data before the image is drawn — so the
answer is known before any model is tested. An independent code Checker scores
model answers 1.0 for correct, 0.0 for wrong, with ±2% tolerance on numbers.
The factory produces a 240-task benchmark (60 per family, 780 questions) with
PDF and dataset exports. A real Gemini test runs live in the browser; all other
leaderboard scores are labelled simulated. Findings show where models fail —
close comparisons and scale traps — so visual errors that could cause wrong
business decisions are caught before they matter.

## How the factory works

Five stages, each checkable on the page:

1. **Image Generator** — seeded code draws the chart. The same seed always
   regenerates the exact same chart, questions and answer key.
2. **Question Generator** — templates write comparison, counting, trend, total,
   share, spatial and scale-trap questions.
3. **Ground Truth Engine** — the reference answer is computed from the data
   table by maths, never by an AI.
4. **Independent Validator** — a task is valid only if the question is visible
   in the image and the answer is present in the image. Otherwise it is
   rejected, with a plain-English reason.
5. **Model Evaluator (Checker)** — plain code compares the model's answer with
   the locked answer key. The tested model never creates the key, never sees
   it, and is never asked to judge itself.

The Pipeline section runs all five stages live on one task, with family,
difficulty and seed controls. A fixed family, difficulty and seed reproduce
the identical task, and every pipeline task gets a unique ID. Around the
pipeline sit the Generator with Graph Levels L1–L4, a 12-task Library, a Quiz,
Model Battle with a real Gemini tester, a 5-task diagnostic with fixed seeds,
an Error Lab demonstrating four failure modes, and a Judge View summary panel.

## Evidence

Validation is the strongest evidence. The first batch run found 19 genuine
defects (8 highest-value ties, 11 duplicate options); the generator was fixed
and the full set re-validated to **240/240 tasks passed, 0 rejected, 0
warnings** — data 240/240, integrity 240/240, image 240/240, 780 questions
re-derived — confirmed both in a Node harness running the page's own engine
and in a live-browser "Validate all 240 tasks" run. The validator code is
unchanged in the final build.

Real model evidence is honest and narrow: **20 real Gemini tests, 20 correct**,
run on 5 December 2026 with `gemini-3.5-flash-lite` on the exported file opened
locally. Every one of the 20 questions was the same type — which category has
the highest value — so this proves the evaluation loop works; it must not be
quoted as a general model score. Difference, total, share-trend and spatial
questions are not yet tested. Simulated leaderboard numbers are labelled as
such and show ranked order only; the simulated percentages were removed, and
the demo table deliberately has no row for the live-tested model.

## Practical impact

The factory turns chart-reading evaluation from a one-off test into a repeatable
process. A team choosing a model for a dashboard product can generate fresh
tasks, run them against a candidate model, and read off where it fails — close
comparisons, truncated axes, colour confusion, trend reversals — before the
model is trusted with real decisions. Because every task is seeded and every
answer is computed from data, any result can be replayed and checked by a
third party. The same machinery also works as a teaching tool: Graph Levels
take a learner from easy charts to expert traps, and the Error Lab shows each
failure mode with a live, checker-verified verdict.

## Team and submission

Team PixelProof (Leader: Kirti Dixit; Member: Keshav Choudhary) built the
factory as a single self-contained web page: open `index.html` in any browser,
no server, no build step, no install. The repository contains the final build
(v48), this brief, the technology stack, the methodology, the full evaluation
results, and the real-test evidence PDF. Judging weights for Track 2 are 25%
working implementation and repeatability, 25% validity and validation evidence,
20% meaningful variation, 15% original approach and engineering judgement, and
15% practical impact and communication.
