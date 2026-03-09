# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Marker converts PDFs, images, and other documents (PPTX, DOCX, XLSX, HTML, EPUB) to Markdown, JSON, HTML, or chunked output. It uses deep learning models (Surya) for layout detection, OCR, and table recognition, with optional LLM enhancement for accuracy.

- **Package name:** marker-pdf (on PyPI)
- **Python:** 3.10+
- **Package manager:** uv

## Common Commands

```bash
# Install
uv sync                     # core only
uv sync --all-extras        # includes DOCX, PPTX, XLSX, EPUB, HTML support

# Run tests (requires GPU runner in CI; downloads models + HuggingFace dataset on first run)
uv run pytest
uv run pytest tests/converters/test_pdf.py  # single file
uv run pytest tests/converters/test_pdf.py::test_name  # single test
uv run pytest -k "test_name"  # by name pattern

# Lint and format (via pre-commit hooks using ruff)
ruff check --fix .
ruff format .

# CLI entry points
marker <dir> <output_dir>           # batch convert directory
marker_single <file> <output_dir>   # single file
marker_chunk_convert <in> <out>     # multi-GPU batch
marker_gui                          # Streamlit web UI
marker_server                       # FastAPI REST server
```

## Architecture

### Pipeline Flow

```
Input File → Provider → DocumentBuilder (layout/line/OCR) → Document (block tree)
→ Processor chain (23+ sequential processors) → Renderer → Output
```

### Core Abstractions (all in `marker/`)

| Layer | Base Class | Location | Purpose |
|-------|-----------|----------|---------|
| **Providers** | `BaseProvider` | `providers/` | Extract raw data from input formats (PDF, image, HTML, etc.) |
| **Builders** | `BaseBuilder` | `builders/` | Construct the Document: layout detection, line detection, OCR |
| **Schema** | `Block` | `schema/blocks/` | Document tree nodes — each BlockType has a block class |
| **Processors** | `BaseProcessor` | `processors/` | Sequential transforms on the document tree |
| **Renderers** | `BaseRenderer` | `renderers/` | Convert document tree to output format |
| **Services** | `BaseService` | `services/` | LLM backends (Gemini, Claude, OpenAI, Ollama, etc.) |
| **Converters** | `BaseConverter` | `converters/` | End-to-end pipelines wiring everything together |

### Key Design Patterns

- **Dependency injection via introspection:** `BaseConverter.resolve_dependencies()` inspects constructor signatures to auto-inject models, config, and services.
- **Block registry:** `schema/registry.py` maps `BlockTypes` enum values to block classes; converters can override via `override_map`.
- **Processor chain:** `PdfConverter.default_processors` defines the ordered processing pipeline. LLM-prefixed processors (`processors/llm/`) only run when `use_llm=True` and an LLM service is configured.
- **Provider registry:** `providers/registry.py` selects the correct provider class based on file extension.

### Configuration System

- Pydantic-based: `settings.py` for global settings, per-class config via `config` dicts
- Config keys are class-scoped: e.g., `{"MarkdownRenderer_remove_blocks": ["PageHeader"]}`
- Sources: CLI args → `ConfigParser` → config dict; also supports JSON config files and `local.env`

### Models

ML models (Surya) are lazily loaded via `models.py:create_model_dict()`. Auto-downloaded from `models.datalab.to` on first use. Device auto-detection: CUDA → MPS → CPU.

## Test Conventions

- Tests use `@pytest.mark.filename("some.pdf")` to select test PDFs from a HuggingFace dataset (`datalab-to/pdfs`)
- Session-scoped fixtures: `model_dict`, `pdf_dataset` (expensive, loaded once)
- Function-scoped fixtures: `pdf_document`, `pdf_converter`, `renderer`
- `@pytest.mark.config({"key": "value"})` passes config to test fixtures
- `@pytest.mark.output_format("json")` selects renderer type
- Tests require model weights and HF_TOKEN for dataset access
