# Transcript Intelligence Platform

Transcript Intelligence Platform is a Python project for processing
advertiser conversation transcripts, extracting structured insights, and
serving the results through analytics and chatbot interfaces. The project
models an end-to-end workflow that starts with Gong-style transcript data,
joins it with account metadata, enriches it with LLM-generated insight
categories, and exposes the output through a Streamlit dashboard.

The repository is self-contained for local development. It can generate
synthetic transcript data, run the ETL and resilience benchmarks, execute
the test suite, and launch the dashboard without requiring production data.

## Overview

The ETL layer is implemented in `src/transcript_intelligence/etl`. It
contains the transcript ingestion and enrichment pipeline, including the
Spark-oriented configuration used for partition tuning, skew-safe joins,
and idempotent output writes.

The chatbot layer is implemented in `src/transcript_intelligence/chatbot`.
It provides a Bedrock client abstraction, structured Pydantic schemas for
transcript insights, and an agent workflow that validates model responses
before returning them to the application.

The observability layer is implemented in
`src/transcript_intelligence/observability`. It includes rate limiting,
token budgeting, circuit breaker behavior, retry handling, fallback
responses, and metric emission patterns for resilient LLM calls.

The dashboard layer is implemented in `src/transcript_intelligence/dashboard`.
It includes the Streamlit application, Plotly visualizations, Athena and
Glue helpers, and degradation detection logic for transcript quality and
sentiment changes.

## Requirements

The project requires Python 3.9 or newer. The local setup uses the included
`Makefile`, which creates a `.venv` environment when virtual environments
are available and falls back to the active Python installation otherwise.
Runtime and development dependencies are declared in `requirements.txt`,
`requirements-dev.txt`, and `pyproject.toml`.

## Setup

Run the setup commands from the project directory:

```bash
cd transcript-intelligence-platform
make install
make data
```

The install command prepares the Python environment and installs the
development dependencies. The data command generates sample transcript and
metadata files under `data/`.

## Testing

Run the test suite with:

```bash
make test
```

Run the benchmark suite with:

```bash
make bench
```

Run the linter with:

```bash
make lint
```

The default full local workflow is:

```bash
make all
```

## Dashboard

Launch the local Streamlit dashboard with:

```bash
make dashboard
```

The dashboard starts on `http://localhost:8501` and reads from the local
sample data unless the AWS-backed integrations are configured separately.

## AWS Configuration

The core project runs locally without AWS credentials. To use live Bedrock,
S3, Athena, or Glue integrations, configure the standard AWS environment
variables before running the relevant commands:

```bash
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
export AWS_DEFAULT_REGION=us-east-1
```

When AWS credentials and the optional AWS dependencies are available, the
dashboard and benchmark code can be pointed at live service-backed data
paths instead of the generated fixtures.

## Repository Layout

```text
transcript-intelligence-platform/
  Makefile
  pyproject.toml
  requirements.txt
  requirements-dev.txt
  benchmarks/
  data/
  docs/
  scripts/
  src/transcript_intelligence/
  tests/
```

The `benchmarks` directory contains throughput, latency, and data-quality
benchmark entry points. The `scripts` directory contains the synthetic data
generator. The `docs` directory contains the detailed design document. The
`tests` directory contains coverage for the chatbot, dashboard, ETL, and
observability modules.

## Useful Commands

```bash
make install
make data
make test
make bench
make lint
make dashboard
make clean
```

## License

This project is licensed under the MIT License. See `LICENSE` for details.
