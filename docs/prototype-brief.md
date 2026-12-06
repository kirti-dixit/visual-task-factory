# Visual Task Factory — Prototype Brief

**Team:** PixelProof  
**Team Leader:** Kirti Dixit  
**Team Member:** Keshav Choudhary  
**Track:** 2 — Visual Task Factory  
**Build:** v48  
**Hackathon:** Innodata AI Hackathon

### The Problem

AI models are increasingly used to interpret charts in business dashboards, financial reports and operational systems. However, they can misread values, comparisons, trends and scales, potentially leading to incorrect business decisions.

Existing benchmarks often rely on fixed questions and may use AI-generated answer keys, making independent evaluation difficult. There is a need for a repeatable system that generates fresh visual tasks with verified answers before testing a model.

### Our Solution

We developed a browser-based prototype that generates synthetic business charts, creates questions about them, calculates reference answers directly from the underlying data and evaluates model responses using an independent code-based Checker.

The system supports multiple chart families, reproducible task generation and progressively challenging visual reasoning tasks.

### How It Works

The factory follows five stages:

1. **Image Generator:** Creates synthetic charts using structured data and a reproducible seed.
2. **Question Generator:** Generates questions involving comparisons, counting, trends, totals, shares and visual reasoning.
3. **Ground Truth Engine:** Calculates correct answers mathematically from the original data, without using AI.
4. **Independent Validator:** Checks task consistency, including question and answer integrity, and provides reasons for rejected tasks.
5. **Model Evaluator:** Compares model responses against the locked reference answers and assigns scores.

A fixed seed reproduces the same task, making results easier to inspect and verify.

### Key Features

- Interactive chart generator with adjustable data.
- Four difficulty levels (L1–L4).
- Library of sample visual reasoning tasks.
- Interactive quiz and Model Battle demonstrations.
- Optional real Gemini API testing.
- Independent validation and error analysis.
- Exportable datasets, questions and evaluation reports.

### Evidence and Results

The benchmark contains **240 tasks and 780 questions** across four chart families.

The final exported validation summary reports:
- 240/240 tasks passing data re-derivation checks.
- 240/240 tasks passing question and option integrity checks.
- Zero rejected tasks and zero warnings.

Image pixel and geometry checks are not included in the exported Node validation summary and are treated separately from those results.

We also conducted **20 real Gemini tests, with 20 correct responses**, using `gemini-3.5-flash-lite`. These tests covered one question type: identifying the category with the highest value. They demonstrate the evaluation workflow, not general model accuracy across all question types. Other Model Battle leaderboard examples are labelled simulated.

### Practical Impact

The prototype helps evaluate where AI models struggle with visual information, including close comparisons, scale interpretation and chart-reading errors. Its reproducible tasks and independently calculated answers make evaluation more transparent and repeatable.

### Team and Implementation

Team PixelProof built the prototype as a self-contained web application. The final v48 build runs locally in a modern browser without requiring a server, installation or build process.
