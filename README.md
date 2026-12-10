# Worksheet Generator

Create configurable CBSE worksheets and render them as clean, print-ready HTML.

[![Live demo](https://img.shields.io/badge/Live%20demo-GitHub%20Pages-0f7668)](https://chandrasen74.github.io/Worksheet-Generator/)

## Live demo

[Open the Worksheet Generator on GitHub Pages](https://chandrasen74.github.io/Worksheet-Generator/)

The Pages build is a static preview of a generated Class 10 Mathematics worksheet. It has no form fields or build step in the browser. Use **Print / Save as PDF** to open the browser print dialog.

![Worksheet Generator preview](screenshot.png)

## What this project does

This repository contains two complementary workflows:

1. **AI-assisted worksheet engine**: edit the configuration block in `MASTER_Worksheet_Engine.md`, then paste the master prompt into an AI assistant with web search. The engine researches the selected topic, builds a knowledge base, generates and validates questions, renders the worksheet, and returns a worksheet, answer key, and audit line.
2. **Python reference implementation**: small standard-library scripts demonstrate the knowledge-base, question-generation, and HTML-rendering pipeline. The checked-in demo renders the bundled sample `questions.json` into `index.html` and `worksheet.html`.

The sample renderer currently uses placeholder multiple-choice choices and assertion/reason statements. The full configuration-driven workflow is documented in the master prompt.

## Features

- Configurable subject, grade, class or section, board, session, chapter, and textbook
- Configurable sections, difficulty, marks, duration, variant, random seed, and excluded question IDs
- MCQ, assertion/reason, VSA, SA, LA, and case-study worksheet shapes
- Formula-based solver reference, question templates, misconception bank, and validity guards
- Deterministic variants when the same seed is reused
- Self-contained HTML with inline CSS, an embedded logo, and no CDN or font dependency
- A4 print layout with print-only styling and per-question page-break protection
- Separate answer-key and audit artifacts

## Language and stack

- **Python 3**: standard library only for the bundled scripts
- **HTML5**: worksheet markup and generated output
- **CSS**: inline, A4-oriented print styling
- **JavaScript**: one small vanilla JS action for the Print / Save as PDF button
- **Hosting**: static GitHub Pages from the `main` branch root
- **Framework/build tool**: none; there is no `requirements.txt` or package manager step

## Install and run locally

### Prerequisites

- Python 3
- Git, if you are cloning the repository

### Clone and generate the demo

```bash
git clone https://github.com/Chandrasen74/Worksheet-Generator.git
cd Worksheet-Generator
python build_kb.py
python generate_questions.py
python render_worksheet.py
```

Run the commands from the repository root. `render_worksheet.py` reads `questions.json` and `logo_green_on_white.png`, then writes:

- `index.html`, the GitHub Pages entry point
- `worksheet.html`, the generated worksheet output

The optional reference scripts are:

```bash
python knowledge_base.py   # prints solver, template, misconception, and guard counts
python kb_builder.py       # writes kb.json
```

To preview locally, serve the repository root so `index.html` is the entry document:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/`.

## Usage

### Configure the AI-assisted generator

1. Open `MASTER_Worksheet_Engine.md` or `PASTE_THIS_PROMPT.txt`.
2. Edit only the `CONFIGURATION` block near the top.
3. Paste the prompt into an AI assistant with web search enabled. Attach the logo when the prompt requests it; `logo_green_on_white.png` is the bundled fallback.
4. Review the returned worksheet, answer key, and audit line before distributing them.

The main configuration inputs are:

| Input | Purpose |
| --- | --- |
| `SUBJECT`, `GRADE`, `CLASS/SECTION`, `BOARD`, `SESSION` | Student and academic context |
| `CHAPTER`, `TEXTBOOK` | Topic and source material |
| `WORKSHEET TYPE` | Practice, revision, unit test, pre-board, and other presets |
| `SECTIONS` | Number and type of question sections |
| `DIFFICULTY` | Easy, Moderate, Hard, HOTS, or Mixed |
| `SHOW MARKS`, `TOTAL MARKS`, `DURATION` | Exam metadata shown in the worksheet |
| `SEED`, `VARIANT` | Reproducible paper variants |
| `OUTPUT` | PDF-ready HTML, DOCX, Markdown, or JSON |
| `ANSWER KEY` | Separate file, separate page, inline, or none |
| `CONTEXT FLAVOUR` | Context style for generated questions |
| `EXCLUDE IDS` | Questions to skip, useful across a term |

### Run the Python pipeline

The bundled scripts do not define command-line flags. Their inputs are the configuration in the Python source and the JSON files in the repository root:

1. `build_kb.py` writes `knowledge_base.json`.
2. `generate_questions.py` creates a randomized 30-question `questions.json` using three sample templates.
3. `render_worksheet.py` reads that JSON and emits the two HTML files.

## Key files

| File | Purpose |
| --- | --- |
| `MASTER_Worksheet_Engine.md` | Full engine prompt, configuration reference, house format, and worked knowledge bases |
| `PASTE_THIS_PROMPT.txt` | Copy-ready version of the master prompt |
| `knowledge_base.py` | Solver functions, question templates, misconceptions, validity guards, and difficulty tiers |
| `generate_questions.py` | Sample question generator |
| `questions.json` | Bundled renderer input with 30 sample questions |
| `render_worksheet.py` | Renders `index.html` and `worksheet.html` |
| `index.html` | GitHub Pages entry point and static worksheet preview |
| `worksheet.html` | Generated worksheet copy with the same inline CSS and JavaScript |
| `build_kb.py`, `kb_builder.py` | Small knowledge-base builder examples |
| `knowledge_base.json`, `kb.json` | Generated reference knowledge-base data |
| `answer_key.md`, `audit.txt` | Sample answer-key and audit artifacts |
| `screenshot.png` | README preview image |
| `LICENSE` | Repository license terms |

## License

Copyright (c) 2026 Chandrasen. All rights reserved.

This repository and its contents are proprietary. No permission is granted to use, copy, modify, merge, publish, distribute, sublicense, or sell copies without prior written permission from the copyright holder. See [LICENSE](LICENSE).
