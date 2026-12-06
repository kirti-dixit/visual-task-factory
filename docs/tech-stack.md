# Visual Task Factory — Technology Stack

**Team:** PixelProof  
**Build:** v48  
**Track:** 2 — Visual Task Factory

### Core Technologies

- **HTML5:** Provides the structure and components of the web application.
- **CSS3:** Handles styling, layout, responsiveness and visual presentation.
- **Vanilla JavaScript:** Powers chart generation, interactions, question creation, validation, scoring and exports.
- **HTML Canvas 2D:** Renders synthetic charts and visual elements directly in the browser.

The application is built as a single-file web application (`index.html`), without a frontend framework or build system.

### Chart Generation and Reproducibility

Charts are generated from structured data using a seeded `mulberry32` pseudo-random number generator. This ensures that the same seed reproduces the same task, including its data, chart, questions and reference answers.

Supported visualisations include bar, line, pie, donut, area, scatter, radar, histogram, combination and traffic-style charts.

### Ground Truth and Validation

The Ground Truth Engine and independent Checker are implemented in plain JavaScript.

- Reference answers are calculated mathematically from the source data.
- The Validator checks data derivation, question and option integrity, and includes browser-side visual checks.
- The Checker compares model responses against the reference answer key.
- Numeric answers use defined tolerances, while names, choices, counts, colours and positions use appropriate exact matching.

No AI model generates or judges its own answer key.

### AI Integration

**Google Gemini API — `gemini-3.5-flash-lite`**

Gemini is used for optional real-model evaluation. Users enter their own API key through the application. It is stored in browser localStorage and is not embedded in the source code or repository.

The application makes an API request only when a user explicitly runs a real test. Without a valid key or successful API response, results are not presented as real model scores.

### Exports and Supporting Libraries

- **jsPDF:** Generates PDF reports, with a built-in fallback PDF writer.
- **Custom ZIP writer:** Packages dataset files using a JavaScript ZIP writer and CRC32 implementation.
- **JSON and CSV:** Support structured dataset and question exports.
- **Self-hosted fonts:** Keep typography available without depending on external font services.

### Architecture

The seeded generator creates a data table that feeds the chart renderer, question generator and Ground Truth Engine. The Validator checks the generated task. Valid tasks can then be evaluated using simulated examples or the optional live Gemini integration. The Checker scores responses against the locked answer key, and results can be exported for inspection.

### Deployment and Dependencies

The prototype runs locally in modern desktop and mobile browsers. It requires no server, database, backend, framework, npm installation or build step. Its core functionality does not require an internet connection. Internet access is needed only for the optional Gemini API evaluation.

**No API keys, passwords or private credentials are included in the submitted source code or repository.**
