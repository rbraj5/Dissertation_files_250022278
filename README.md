# LLM-Based Text-to-SQL Dissertation Project

This repository contains the reproducibility package for my MSc Data Science dissertation on using local large language models to automate SQL generation from natural-language questions over operational sensor data.

## Project Overview

Operational analysts and facilities stakeholders often depend on manual SQL writing to answer questions about telemetry data. This project explores whether a local LLM-based Text-to-SQL system can reduce that friction while still meeting practical deployment requirements.

The system converts natural-language questions into PostgreSQL queries over anonymised sensor data and returns answers through a guarded, read-only workflow. The dissertation focuses on how prompt context grounding affects SQL reliability under real constraints such as latency, cost predictability, privacy, and auditability.

## What I Built

- A local Text-to-SQL application that turns natural-language questions into PostgreSQL queries
- A guarded execution layer with read-only SQL enforcement and deterministic time handling
- Tiered context-grounding strategies for schema facts, semantic mappings, and executability support
- An offline evaluation pipeline to compare prompt grounding, execution accuracy, prompt budget, and latency
- A Streamlit-based interface and reproducibility assets for rerunning the experiments

## Key Technical Areas

- Python
- PostgreSQL
- LLMs / GenAI
- Text-to-SQL
- Prompt engineering
- Context grounding
- Streamlit
- SQL safety controls
- Offline evaluation and analysis

## Evaluation Focus

The dissertation studies how different grounding tiers affect:

- SQL reliability
- Execution accuracy
- Prompt budget
- Latency
- Practical deployment trade-offs

The included reproducibility materials support evaluation of two local models across three grounding tiers using logged captures and offline scoring.

## Repository Contents

The main reproducibility package is stored in:

- `250022278_Dissertation_files_Github.zip`

Inside that package you will find:

- application code such as `app.py`, `nl2sql.py`, `db.py`, `schema.py`
- evaluation scripts such as `eval_capture.py`, `eval_execute_local.py`, `eval_offline_all3modes.py`
- notebooks and visualisations
- SQL setup files and runbooks
- UI screenshots and output reports

## Reproducibility Notes

If you only want to reproduce the reported metrics, the package contains executed logs and offline scoring scripts.

If you want to rerun end-to-end capture, you will need:

- a populated local PostgreSQL database
- local model serving via Ollama
- the required raw dataset referenced in the runbook

## Why This Work Matters

This project is not only about building a chatbot UI. Its main value is automating a manual SQL-based analytics workflow and evaluating how to make LLM-generated SQL more reliable under practical deployment constraints.
