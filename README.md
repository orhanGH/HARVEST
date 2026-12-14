# HARVEST

HARVEST explores digitizing historical agricultural statistics from scanned documents with OCR. The repository currently contains model wrappers, setup notes, scheduler scripts, and documentation under `scripts/` for the OCR-to-data workflow.

## Workflow

1. Prepare document-page or table-crop images.
2. Run an OCR backend to produce its raw text or structured output.
3. Convert OCR output with a deterministic parser into the shared HARVEST data schema.
4. Validate the extracted records before using them downstream.

OCR is responsible for reading the page, not deciding the final data values. Parsers preserve country rows and applicable continent/world totals, discard headers and footnotes, and map the 1925 values by fixed position. For a row containing nine numeric values, the 1925 area, production, and yield are the 3rd, 6th, and 9th values respectively.

## OCR backends

The checked-in wrappers and backend-specific setup instructions are in `scripts/ocr_models/`:

- **Tesseract** — lightweight text and word-box baseline
- **PaddleOCR / PP-StructureV3** — structured document/table extraction
- **Chandra OCR** — structured Markdown/HTML/JSON output
- **Surya** — OCR, layout, reading order, and table recognition

Backend installation requirements vary; see the corresponding `INSTALL.md` files before running a wrapper. GPU support may be required or beneficial for some models.

## Repository guide

- `scripts/README.md` — OCR benchmark structure and expected data flow
- `scripts/ocr_models/README.md` — overview of OCR options
- `scripts/parsers/README.md` — normalized schema and parsing rules
- `scripts/pipeline/` — pipeline entry point and related scripts
- `scripts/postprocess/` — result validation utilities
- `scripts/slurm/` — example CPU/GPU batch jobs
- `scripts/marvin/` — Marvin/Tesseract setup and deployment helpers

**Current repository note:** this checkout contains the `scripts/` tree but no root package manifest or the `harvest_ocr` package imported by `scripts/pipeline/run_pipeline.py`. Treat that entry point as requiring the corresponding package to be supplied before running it; use the backend-specific setup guides for the available OCR wrappers.

## About me

Hi, I'm **Orhan Ugur** ([@orhanGH](https://github.com/orhanGH)). This repository is part of my work in machine learning, physics, data processing, and software development.
