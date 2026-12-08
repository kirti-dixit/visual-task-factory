# Visual Task Factory — Technology Stack

**Team:** PixelProof  
**Build:** v48  
**Track:** 2 — Visual Task Factory

## 1. Core Technologies

- **HTML5:** Provides the structure and interface of the application.
- **CSS3:** Handles styling, responsive layouts, visual presentation and accessibility-related states.
- **Vanilla JavaScript (ES6+):** Powers chart generation, seeded task creation, question generation, validation, scoring, user interactions and exports.
- **HTML Canvas 2D:** Renders synthetic charts and the decorative globe directly in the browser.

The prototype is a self-contained, single-file web application in `index.html`. It does not use a frontend framework, package manager or build process.

## 2. Chart Generation and Reproducibility

- A seeded **mulberry32 pseudo-random number generator** creates repeatable chart data.
- Reusing the same family, difficulty and seed reproduces the same task, including its data, chart, questions and reference answers.
- Supported chart and visual families include **bar, line, pie, donut, area, scatter, radar, histogram, combination and traffic-style visuals**.
- The benchmark contains **240 tasks and 780 questions** across bar, line, pie and traffic families.

## 3. Ground Truth, Validation and Scoring

The Ground Truth Engine, Independent Validator and Checker are implemented in plain JavaScript.

- **Ground Truth Engine:** Calculates reference answers from the underlying data table before the chart is rendered; an AI model does not create the answer key.
- **Independent Validator:** Checks task data, question and option integrity, and whether the question and answer are supported by the rendered visual.
- **Checker:** Compares a model's response against the locked reference answer using the application's defined matching rules. Names use exact matching; numeric answers use the documented tolerance; trend answers are checked by direction.
- The Tester does not receive the answer key. The Checker evaluates its response independently.

## 4. Optional AI Integration

**Google Gemini API — `gemini-3.5-flash-lite`**

The Real Gemini Tester provides an optional live model-evaluation path.

- A user supplies their own Gemini API key through the Model Battle settings in the application.
- The key is stored in that user's browser `localStorage` and is used for requests to Google's Gemini API.
- The key is not embedded in the source code and is not included in the repository.
- A real result is shown only when a live API call succeeds. If no key is available or the call fails, the application does not present a simulated response as a real score.
- Live Gemini testing works on the GitHub Pages deployment as well as when the application is opened locally. Internet access is required for this optional feature, and API usage may incur charges under Google's pricing.

## 5. Exports and Supporting Implementations

- **PDF reports:** Generated in the browser using jsPDF, with a built-in fallback PDF writer.
- **Dataset ZIP:** Created using a custom JavaScript ZIP writer with CRC32 support.
- **JSON and CSV:** Used for structured benchmark and question exports.
- **Self-hosted fonts:** Keep the interface typography available without relying on an external font service.

Exports are generated on demand in the browser; the application does not upload them to a project backend.

## 6. Architecture and Workflow

The application follows a five-stage pipeline:

1. **Image Generator** creates a chart from seeded structured data.
2. **Question Generator** creates chart-reading questions from that data.
3. **Ground Truth Engine** calculates the reference answers.
4. **Independent Validator** checks that the task is valid and supported by the visual.
5. **Model Evaluator / Checker** scores the Tester's response against the locked answer key.

The same generated task can be reproduced from its seed. The application also includes a task library, quiz, validation checker, error demonstrations, simulated model examples and optional real Gemini testing.

## 7. Deployment, Dependencies and Requirements

- **Hosting:** The static application is deployed through **GitHub Pages**.
- **Local use:** The `index.html` file can also be opened in a modern desktop or mobile browser.
- **Backend:** No project server, database or custom backend is required.
- **Build tooling:** No npm installation, package manager or compilation step is required.
- **Connectivity:** Core chart generation, question generation, validation and scoring run in the browser. Internet access is required for the optional live Gemini API test.

No API keys, passwords or private credentials are included in the submitted source code or repository.
