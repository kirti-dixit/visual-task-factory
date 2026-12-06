# Visual Task Factory — Technology Stack

**Team PixelProof** — Team Leader: Kirti Dixit · Member: Keshav Choudhary
**Build v48** · Innodata AI Hackathon, Track 2

## Overview

Single-file web app: HTML, CSS, vanilla JavaScript. Canvas-rendered synthetic
charts (bar, line, pie, donut, area, scatter, radar, histogram, combo, traffic
scenes) with seeded generation for full repeatability. Canvas 2D decorative
globe. Ground-truth engine and independent Checker in plain JavaScript (exact
match; ±2% / ±1 numeric tolerance). Real-model probe via Google Gemini API
(`gemini-3.5-flash-lite`), key stored only in the user's browser localStorage,
never in code or repo. PDF exports via jsPDF with a built-in fallback PDF
writer. No server, no database, no API key in the submission.

## The pieces, and why each one

**HTML, CSS, vanilla JavaScript — one file.** The whole factory is a single
self-contained HTML file (`index.html`, 3,159,509 bytes). There is no framework,
no build step and no package install: a judge opens the file in any modern
browser and the factory runs. Keeping it dependency-free also removes the most
common failure mode of a demo — a missing CDN or a broken install — because
the page makes zero external requests at load.

**Canvas 2D charts with seeded generation.** Every chart is drawn on a
`<canvas>` by plain JavaScript from a data table. The data comes from a seeded
mulberry32 pseudo-random generator: the benchmark uses seeds `3000 + i * 13`,
and the same seed always regenerates the exact same data, chart, questions and
answer key. Determinism is the point — a judge can replay any task from its
seed and get the identical task. The decorative globe is also Canvas 2D; it is
decorative only and plays no part in the benchmark.

**Ground-truth engine, Checker and Validator in plain JavaScript.** The
reference answer is computed from the data table by arithmetic before the
image is drawn. The Validator independently re-derives every answer from the
data model, checks ties and duplicate options, and samples the rendered image
(bar heights ±10% / ±8px; the line path is sampled, not traced). The Checker
scores model answers 1.0 or 0.0: exact match for names, choices, counts,
colours and positions; ±2% or ±1 unit for numbers; direction only for trends.
All three are plain code with no AI inside — the tested model can never
influence its own score.

**PDF exports via jsPDF, bundled locally.** jsPDF is shipped inside the file,
not loaded from a CDN. If it ever failed to load, a built-in text-only fallback
PDF writer takes over, so exports never depend on the network. The Findings
Report PDF, Pipeline PDF and Real Gemini Results PDF are all produced this way.

**Dataset ZIP via a hand-rolled ZIP writer.** The dataset export (dataset.json,
questions.csv, validation summary, README and 12 library images) is assembled
by the page's own store-only ZIP writer with its own CRC32 — no library, no
server, no upload. (The `evidence/dataset.zip` in this repository is a
Node-generated copy of that bundle; it omits the 12 library images because
they need browser canvas rendering.)

**Google Gemini API (`gemini-3.5-flash-lite`) — the optional live probe.** The
only external call the page ever makes is a POST to Google's Gemini API, and
only when the user runs a real test. The API key is entered in the settings
box on the site, stored only in the user's browser localStorage, and sent only
to Google's API with a 30-second timeout. It never appears in the code, the
repository, any log entry or any export. With no key, or if the call fails, the
page honestly shows SIMULATED and records no score.

**Fonts self-hosted.** All fonts are bundled in the file, so the page renders
identically where Google Fonts is blocked.

## How the pieces connect

A seed feeds the mulberry32 generator, which produces a data table. The data
table feeds three things at once: the Canvas chart, the question templates, and
the ground-truth engine. The Validator checks the finished task (question
visible, answer present, options sound, image geometry plausible) and either
passes it or rejects it with a plain-English reason. A passed task goes to the
model — either a simulated battle card or, in Stage 5 of the Pipeline, the real
Gemini probe — and the Checker scores the reply against the locked answer key.
Results flow into the Findings panel and the per-type real-results table, and
can be exported as PDF, JSON, CSV or ZIP. The Gemini probe is a side call off
this flow, never part of the answer key.

## What is NOT used

No server, no database, no backend of any kind. No framework, no build tool,
no npm install. No external scripts, stylesheets or fonts at load. No
credentials, tokens or API keys anywhere in the submission. No tracking, no
analytics, no data leaves the browser except the single Gemini API call the
user explicitly triggers with their own key.

## Running it

Open `index.html` in any modern browser, desktop or phone. No install, no
command line, no network connection needed for the factory itself — the only
step that needs the network is the optional live Gemini probe.
