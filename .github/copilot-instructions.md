<!-- Auto-generated guidance to help AI coding agents work productively in this repo. -->
# Copilot / AI Agent Instructions

Purpose: quickly orient an AI coding agent to be immediately useful in this repository.

**Project Overview**
- **Nature:** Notebook-first exploratory project. Primary code lives in the `notebooks/` folder; data is stored in `data/`; dependency pins are in `requirements.txt`.
- **Examples:** `notebooks/image-classifier.ipynb`, `notebooks/chatbot.ipynb`, and `data/American Heritage National Bank_20250930_20260113100854.json` are representative artifacts.

**Big-picture architecture & intent**
- This repo contains analysis and experiments rather than a packaged application. Expect ephemeral notebooks that demonstrate models/visualizations rather than production-ready modules.
- When asked to add reusable code, extract logic out of notebooks into a new `src/` module (create it) and update `requirements.txt` if new libraries are required.

**Developer workflows (concrete commands)**
- Install dependencies: `python -m venv .venv && .venv/bin/pip install -r requirements.txt` (or `pip install -r requirements.txt`).
- Start Jupyter: `python -m jupyter lab` or `jupyter notebook` and open the files in `notebooks/`.
- When adding libraries, update `requirements.txt` and prefer minimal, pinned entries.

**Notebooks conventions & patterns**
- Treat notebooks as experimental artifacts. For new feature work, prefer creating a Python module under `src/` and a small driver notebook that demonstrates usage.
- Notebooks contain outputs; minimize unrelated output noise in PRs (clear outputs or keep diffs focused on code changes when possible).

**Data & external dependencies**
- Data files live in `data/`. Examples may be large and/or sensitive — be conservative when printing or committing derived datasets.
- No external services or APIs are configured in the repository; any integration should be explicitly added and recorded in `requirements.txt` and `README.md`.

**Patterns the agent should follow (project-specific)**
- Prefer small, incremental notebook edits that preserve reproducibility (include the exact env packages in `requirements.txt`).
- When converting notebook code to `.py`, preserve the data-loading paths used in the notebooks (use relative `data/` paths).
- If introducing scripts/tests, add a lightweight `tests/` folder and a `pytest` dependency entry in `requirements.txt`.

**Files to check first when answering or changing behavior**
- README.md — project intent.
- requirements.txt — environment and dependency surface.
- notebooks/ — source of truth for experiments and reproducible examples.
- data/ — sample data inputs; reference specific filenames when relevant.

If an existing `.github/copilot-instructions.md` exists, preserve its non-conflicting content and append or update the sections above.

If anything here is unclear or you want more detail about a specific notebook or workflow, ask for the exact target (notebook filename or desired outcome) and I'll provide more context.
