# 🔬 research-engine — PRISMA-traceable literature review CLI

> **Ask a research question. Get a review you can defend.** A local-first, human-in-the-loop CLI that plans your search, queries the major scholarly databases, deduplicates the corpus, and checks every AI claim against the exact PDF page it cites.

![Platform: Linux, macOS, Windows](https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows-informational)
![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue)
![APIs: OpenAlex, Crossref, Semantic Scholar](https://img.shields.io/badge/APIs-OpenAlex%20%7C%20Crossref%20%7C%20Semantic%20Scholar-green)
![Local-first](https://img.shields.io/badge/storage-local%20SQLite-success)
![License: MIT](https://img.shields.io/badge/license-MIT-yellow)

**research-engine** connects your LLM of choice to **OpenAlex**, **Crossref**, **Semantic Scholar**, and **Unpaywall**, your local **Zotero** library, and **PDF** full texts — storing every query, result, and verified claim in a single **SQLite** database. Nothing is hidden behind a black box: each step is logged, reproducible, and auditable.

---

## 📑 Table of Contents

- [Why research-engine?](#-why-research-engine)
- [60-Second Start](#-60-second-start)
- [How It Works](#-how-it-works)
- [Features](#-features)
- [Requirements](#-requirements)
- [Installation](#-installation)
- [Quickstart Workflow](#-quickstart-workflow)
- [CLI Reference](#-cli-reference)
- [Configuration](#-configuration)
- [Troubleshooting](#-troubleshooting)
- [FAQ](#-faq)
- [Development and Testing](#-development-and-testing)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🤔 Why research-engine?

A rigorous literature review usually means juggling half a dozen browser tabs, copy-pasting queries across databases, manually deduplicating overlapping exports, losing track of PRISMA counts, and hoping the AI summary actually matches the paper. research-engine turns that into one reproducible pipeline:

| The problem | What research-engine does |
|---|---|
| 🔍 Queries scattered across databases | **One plan, many APIs** — OpenAlex, Crossref, and Semantic Scholar run from a single approved search plan |
| 📋 PRISMA numbers you cannot reconstruct | **Provenance in SQLite** — every run, result count, and added record is logged |
| 🧹 Duplicate-heavy exports | **Automatic deduplication** — DOI → source IDs → normalized title/author/year, without overwriting richer metadata |
| 🤖 Hallucinated citations | **Page-level verification** — every LLM-extracted claim is checked against the exact cited page text |
| 📚 Unknown overlap with your library | **Read-only Zotero cross-check** — see what you already own, stage the rest as BibTeX |
| 🙈 AI acting on its own | **Human approval gate** — the planner pauses before any API call runs |

---

## ⚡ 60-Second Start

```bash
# 1) Clone and install (uv recommended)
git clone https://github.com/mur-labs/research-engine.git
cd research-engine
uv sync

# 2) Point it at your LLM endpoint
cp .env.example .env        # then edit .env

# 3) Check the environment and initialize the database
uv run research-engine doctor
uv run research-engine init

# 4) Plan your first review
uv run research-engine plan new "How does affective polarization affect democratic institutional trust?"
```

Inspect the generated plan, approve the queries you want, then execute them:

```bash
uv run research-engine plan show latest
uv run research-engine plan approve latest
uv run research-engine search execute --plan latest --limit 25
```

---

## 🧠 How It Works

```text
 ❓ Research question
     │   LLM planner: concepts, synonyms, competing explanations
     ▼
 📝 Search plan  ───  you inspect and approve  ───
     │   OpenAlex + Crossref + Semantic Scholar
     ▼
 🗃️ Deduplicated corpus (SQLite)
     │   DOI → source IDs → normalized title/author/year
     ▼
 📚 Zotero cross-check  →  staged BibTeX for what you don't own
     │   Unpaywall resolves open-access links
     ▼
 📄 PDF page text (1-indexed, scanned files flagged)
     │   deterministic claim-by-claim verification
     ▼
 📊 PRISMA synthesis report (Markdown)
```

Every arrow writes to the same SQLite database, so your methodology section is a query away — not a memory exercise.

---

## ✨ Features

- 🧭 **Planner with an approval gate:** Your research question becomes core concepts, synonyms, competing explanations, and database-specific queries — then execution waits for **your explicit approval**.
- 🔁 **Multi-API discovery:** OpenAlex, Crossref, and Semantic Scholar are queried from one plan, with per-API rate limits and polite-pool contact emails.
- 🗃️ **Deduplication that keeps the best metadata:** Records are matched by DOI, then source IDs, then normalized title/author/year; richer records win.
- 📈 **PRISMA provenance built in:** Search runs, result counts, and newly added records are logged so flow numbers are always auditable.
- 🔒 **Strict read-only Zotero access:** Inspects `zotero.sqlite` with `?mode=ro`, never writes to your library, and stages missing papers into a clean BibTeX file.
- 🔗 **Open-access resolution:** Unpaywall fills in OA links in batch; anything unresolved lands in a manual retrieval queue.
- 📄 **Page-aware PDF processing:** Extracts 1-indexed page text with `pypdf` and automatically flags scanned PDFs that need OCR.
- ✅ **Verified evidence, not hallucinations:** Every LLM-extracted claim is checked deterministically against the exact text on the cited page, then shown in a synthesis table.
- 🧩 **Choose your LLM:** Any OpenAI-compatible endpoint — local LiteLLM, Ollama, vLLM, or a cloud API.
- 🧪 **Tested, dependency-light:** 37 tests across 12 modules; runtime deps are `httpx`, `pydantic`, `typer`, `rich`, `pypdf`, `pyyaml`, `python-dotenv`, and stdlib `sqlite3`.

---

## 🧰 Requirements

| Component | Requirement |
|---|---|
| **Operating Systems** | **Linux**, **macOS**, and **Windows** |
| **Python** | **3.12+** |
| **LLM Endpoint** | Any OpenAI-compatible API (local via LiteLLM, Ollama, vLLM, or cloud) |
| **Zotero (Optional)** | Local Zotero desktop library (defaults to `~/Zotero`) |
| **Network** | Required for scholarly APIs and Unpaywall; the corpus itself stays local |

All runtime dependencies (`httpx`, `pydantic`, `typer`, `rich`, `pypdf`, `pyyaml`, `python-dotenv`, and Python's built-in `sqlite3`) are cross-platform and MIT/BSD-compatible.

> 💡 **Note:** A contact email for OpenAlex, Crossref, and Unpaywall puts you in their polite pools and dramatically reduces rate-limit errors.

---

## 🛠️ Installation

### Option 1: Using `uv` (Recommended)

```bash
git clone https://github.com/mur-labs/research-engine.git
cd research-engine
uv sync
uv run research-engine --help
```

### Option 2: Using `pip` and `venv`

```bash
git clone https://github.com/mur-labs/research-engine.git
cd research-engine
python -m venv .venv
```

Activate the virtual environment:

```bash
# Linux / macOS
source .venv/bin/activate
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
# Windows (cmd)
.venv\Scripts\activate.bat
```

Then install:

```bash
pip install -e .
research-engine --help
```

---

## 🚀 Quickstart Workflow

```bash
# 1. Generate a structured search plan (draft)
research-engine plan new "How does affective polarization affect democratic institutional trust?"

# 2. Inspect and approve the queries you want to run
research-engine plan show latest
research-engine plan approve latest

# 3. Execute approved searches across OpenAlex, Crossref, and Semantic Scholar
research-engine search execute --plan latest --limit 25

# 4. Browse or export your deduplicated corpus
research-engine works list
research-engine works export --format bibtex -o data/works_export.bib

# 5. Cross-reference with local Zotero and stage missing papers
research-engine zotero sync-status
research-engine zotero stage

# 6. Resolve Open Access PDF links via Unpaywall & inspect the manual queue
research-engine access resolve
research-engine access queue

# 7. Process a PDF and extract page-verified claims
research-engine pdf process path/to/paper.pdf --work-id <work_id>
research-engine evidence extract path/to/paper.pdf --work-id <work_id>
research-engine evidence table

# 8. Run iterative gap analysis and compile the final PRISMA synthesis report
research-engine search refine --plan latest
research-engine report --plan latest -o data/research_report.md
```

For a detailed walkthrough of every step, see the **[End-to-End Workflow Tutorial](docs/tutorial.md)**.

---

## 🎹 CLI Reference

| Command Group | Command | Purpose |
| :--- | :--- | :--- |
| **Diagnostics** | `research-engine doctor` | Validate Python, DB, Zotero, and AI router status |
| | `research-engine init` | Initialize database tables and runtime folders |
| | `research-engine version` | Print the installed version |
| **Planning** | `research-engine plan new "<question>"` | Formulate a theoretically grounded search plan |
| | `research-engine plan show latest` | Inspect the search plan as formatted Markdown |
| | `research-engine plan approve latest` | Approve plan queries for execution |
| **Search** | `research-engine search execute --plan latest` | Query OpenAlex, Crossref, and Semantic Scholar |
| | `research-engine search results` | Review run logs and PRISMA counts |
| | `research-engine search refine --plan latest` | Run gap analysis and generate refinement queries |
| **Corpus** | `research-engine works list` | Browse deduplicated scholarly works |
| | `research-engine works export --format bibtex` | Export the corpus to BibTeX or CSV |
| **Zotero** | `research-engine zotero status` | Inspect the local Zotero database and PDF counts |
| | `research-engine zotero sync-status` | Cross-reference works against Zotero items |
| | `research-engine zotero stage` | Stage unimported works to BibTeX for Zotero |
| **Retrieval** | `research-engine access queue` | View/export the manual institutional retrieval queue |
| | `research-engine access resolve` | Batch-resolve Open Access links via Unpaywall |
| **PDF & Evidence** | `research-engine pdf process <file.pdf>` | Extract 1-indexed page text and detect scans |
| | `research-engine evidence extract <file.pdf>` | Extract claims with verified page citations |
| | `research-engine evidence table` | Display the structured evidence synthesis table |
| **Synthesis** | `research-engine report --plan latest` | Compile the PRISMA synthesis report |

---

## ⚙️ Configuration

Copy `.env.example` to `.env` and fill in your LLM endpoint and polite-pool email:

```bash
cp .env.example .env
```

```dotenv
# OpenAI-compatible LLM endpoint (local LiteLLM/Ollama or cloud)
RESEARCH_ENGINE_LLM__API_KEY=anything
RESEARCH_ENGINE_LLM__BASE_URL=http://localhost:5000/v1
# RESEARCH_ENGINE_LLM__MODEL=smart

# Polite-pool contact email for academic APIs
RESEARCH_ENGINE_APIS__OPENALEX__EMAIL=researcher@example.com
RESEARCH_ENGINE_APIS__CROSSREF__EMAIL=researcher@example.com
RESEARCH_ENGINE_APIS__UNPAYWALL__EMAIL=researcher@example.com

# Optional overrides
# RESEARCH_ENGINE_APIS__SEMANTICSCHOLAR__API_KEY=your_key_here
# RESEARCH_ENGINE_ZOTERO__DATA_DIR=~/Zotero
```

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RESEARCH_ENGINE_LLM__BASE_URL` | `http://localhost:5000/v1` | OpenAI-compatible endpoint |
| `RESEARCH_ENGINE_LLM__API_KEY` | `anything` | Endpoint key (local servers usually ignore it) |
| `RESEARCH_ENGINE_LLM__MODEL` | `smart` | Model alias sent to the endpoint |
| `RESEARCH_ENGINE_APIS__OPENALEX__EMAIL` | `user@example.com` | Polite-pool contact |
| `RESEARCH_ENGINE_APIS__CROSSREF__EMAIL` | `user@example.com` | Polite-pool contact |
| `RESEARCH_ENGINE_APIS__UNPAYWALL__EMAIL` | `user@example.com` | Polite-pool contact |
| `RESEARCH_ENGINE_APIS__SEMANTICSCHOLAR__API_KEY` | _(none)_ | Optional, raises rate limits |
| `RESEARCH_ENGINE_ZOTERO__DATA_DIR` | `~/Zotero` | Local Zotero library |

You can also customize defaults in [config.yaml](config.yaml):

| Key | Default | Purpose |
|---|---|---|
| `database.path` | `data/research_engine.db` | SQLite database location |
| `apis.*.rate_limit_per_second` | OpenAlex 10, Crossref 10, Semantic Scholar 1 | Per-API throttling |
| `zotero.bibtex_export_dir` | `data/zotero_exports` | Where staged BibTeX lands |
| `retrieval.pdf_storage_dir` | `data/pdfs` | Where processed PDFs are kept |
| `retrieval.max_pdf_size_mb` | `50.0` | Reject oversized PDFs |

Environment variables (and `.env`) take precedence over `config.yaml`.

---

## 🩺 Troubleshooting

<details>
<summary><b>🔍 <code>research-engine: command not found</code></b></summary>

The console script lives inside the virtual environment. Activate it first, or prefix commands with `uv run`:

```bash
uv run research-engine --help
```
</details>

<details>
<summary><b>🔌 LLM endpoint connection refused</b></summary>

Check that `RESEARCH_ENGINE_LLM__BASE_URL` points at a running OpenAI-compatible server and that the path ends in `/v1`:

```bash
curl http://localhost:5000/v1/models
```

`research-engine doctor` reports the endpoint and model it is using.
</details>

<details>
<summary><b>🚦 HTTP 429 / rate-limit errors from scholarly APIs</b></summary>

Set a real contact email for each API in `.env` so you land in the polite pool, and lower `apis.*.rate_limit_per_second` in `config.yaml` if needed. A Semantic Scholar API key removes the strictest limit.
</details>

<details>
<summary><b>📄 <code>pdf process</code> says the document is scanned</b></summary>

`pypdf` extracts no text from image-only PDFs, and the CLI flags them explicitly. Run OCR (e.g. `ocrmypdf`) first, then process the searchable PDF so page-level verification has real text to compare against.
</details>

<details>
<summary><b>📚 Zotero database is locked or missing</b></summary>

The engine opens `zotero.sqlite` in strict read-only mode (`?mode=ro`). If the path is wrong, set `RESEARCH_ENGINE_ZOTERO__DATA_DIR`; if Zotero is mid-sync, retry once it settles.
</details>

<details>
<summary><b>🗃️ Database schema looks outdated</b></summary>

Run `research-engine init` again — it applies pending schema migrations and recreates any missing runtime folders without touching your records.
</details>

---

## ❓ FAQ

**Does my library or PDF leave my machine?**
The corpus, PDFs, and Zotero data stay local in SQLite and `data/`. Only the text you send to your chosen LLM endpoint leaves — and you can point that at a local server (LiteLLM, Ollama, vLLM) to keep everything on-device.

**Does it write to my Zotero library?**
No. Zotero is opened read-only; missing papers are staged as a BibTeX file that *you* import.

**Does it download PDFs automatically?**
It resolves open-access links via Unpaywall and keeps a manual retrieval queue for everything else. Downloads stay under your control by design.

**Which databases does it search?**
OpenAlex, Crossref, and Semantic Scholar, with Unpaywall for open-access locations.

**How is this different from just prompting an LLM?**
The LLM only plans queries and extracts candidate claims. Search execution, deduplication, PRISMA accounting, and claim verification are deterministic code, and every claim must match the cited page text.

**Can I use it for a systematic review?**
The planner supports `exploratory` and `systematic` modes, and PRISMA counts are logged per run — but the methodology is still yours to define and defend.

**Does it cost anything?**
The tool is free and MIT-licensed. The scholarly APIs are free; a contact email is all they ask. You pay only for whatever LLM endpoint you choose.

**Which Python version do I need?**
3.12 or newer.

---

## 🧪 Development and Testing

```bash
uv sync --extra dev
uv run --extra dev pytest
```

The suite covers 37 tests across CLI, config, connectors, database, deduplication, evidence, PDF processing, planner, provenance, refinement, and Zotero modules.

---

## 🤝 Contributing

1. Fork the repository and create a feature branch from `main`.
2. Install dev dependencies (`uv sync --extra dev` or `pip install -e ".[dev]"`).
3. Add or update tests for your changes and ensure `uv run --extra dev pytest` passes.
4. Keep dependencies MIT/BSD/Apache-2.0 compatible and never commit `.env`, API keys, or local `data/` files.
5. Open a pull request with a clear description of your change.

If this project saves you a week of tab-juggling, a ⭐ helps others find it.

---

## 📄 License

This project is licensed under the MIT License (Copyright (c) 2026 `mur-labs` contributors) — see the [LICENSE](LICENSE) file for details.

---

<sub>**Keywords:** literature review automation, PRISMA flow diagram, systematic review tool, academic research CLI, OpenAlex API, Crossref API, Semantic Scholar API, Unpaywall open access, Zotero BibTeX export, PDF claim verification, citation hallucination detection, evidence synthesis, local-first research assistant, LLM literature search, Python research tool</sub>
