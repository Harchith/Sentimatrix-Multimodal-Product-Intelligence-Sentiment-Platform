# Project Directory Structure – Sentimatrix

This document describes the modular structure of the **Sentimatrix** Python project, designed for packaging as a PyPI module and supporting scalable development. The layout emphasizes separation of concerns between scraping, analysis, tools, and utilities.

---

## Root Directory Layout

```
sentimatrix/
│
├── scraper/                # Submodule for web scraping and data collection
│   ├── tools/              # Utilities and helper tools used by scrapers
│   ├── agent/              # AI logic to choose scraping strategies dynamically
│   └── __init__.py         # Individual scrapers (e.g., amazon_scraper.py)
│
├── analyser/               # Submodule for processing and sentiment analysis
│   ├── agent/              # Contains ML models and analytical pipelines
│   └── __init__.py         # Modules for text/image/video analysis
│
├── config/                 # Optional: Configuration settings and constants
│
├── utils/                  # Shared utilities
│
├── __init__.py
├── main.py                 # Optional: Pipeline runner (scraping → analysis)
docs/                       # contains all the documents
tests/                      # contains all the unit test
pyproject.toml              # Modern Python build system config
setup.py                    # PyPI packaging configuration
```

---

## Module Descriptions

### `sentimatrix/`

The main package root, which should be named consistently with the module name published to PyPI. This directory contains all logic divided into submodules and is the entry point for importing functions in external projects.

---

### `scraper/`

This module is responsible for **autonomous data collection** from external platforms such as e-commerce sites, social media, and forums.

* **`tools/`**
  Contains reusable scripts and helpers required by scraping modules. Typical components include:

  * HTML parsers
  * Proxy managers
  * URL sanitizers
  * Cookie/session handlers

* **`agent/`**
  Implements intelligent agents that dynamically:

  * Select which scraper to use based on user input or data category
  * Adjust scraping strategies based on content type
  * Incorporate rule-based or ML-guided decision-making

* **Scrapers**
  Core scraper modules (e.g., `amazon_scraper.py`, `reddit_scraper.py`) that directly fetch and parse data from external websites.

---

### `analyser/`

This module processes the raw data collected by the scraper and performs **sentiment analysis, summarization, and report generation**.

* **`agent/`**
  Contains the underlying models and logic for analysis, including:

  * Text-based sentiment classifiers
  * Multilingual support handlers
  * Image/video emotion recognition modules
  * Review summarization engines

* **Analysis Pipelines**
  Scripts that run full analysis flows — for instance, generating product perception reports or influencer performance summaries.

---

### `config/` *(Optional)*

Holds configuration files or constants, including:

* API keys (if external services are used)
* Default model or scraper settings
* Environment-specific variables

---

### `utils/`

Shared utility functions that are used throughout the project, such as:

* Logging setup
* Text preprocessing (cleaning, tokenization)
* Data formatting or conversion helpers

---


### `main.py` *(Optional)*

Main orchestration script combining scraping, analysis, and reporting into one pipeline. Useful for:

* Testing full flows locally
* Providing a single entry point for batch execution

---

### `setup.py` and `pyproject.toml`

Required files for packaging the project as a PyPI-distributable module. These files define:

* Metadata (name, version, author)
* Install requirements
* Build configuration

---

## Notes for PyPI Packaging

* Ensure **all folders** that are meant to be imported (like `scraper`, `analyser`, etc.) include an `__init__.py` file.
* The top-level directory (likely also named `sentimatrix/`) should match the import path for the module.
* Use `setup.py` or `pyproject.toml` to declare your packages and dependencies.
