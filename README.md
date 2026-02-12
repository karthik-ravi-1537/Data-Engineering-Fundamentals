# Data Engineering Fundamentals

A minimal, local-first data pipeline that ingests stock market data from a public API, cleans and transforms it with pandas, stores it in DuckDB, and serves a FastAPI dashboard.

No cloud accounts, no Docker, no Spark — just Python.

## Quick Start

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python pipeline.py
```

See [PLAN.md](PLAN.md) for architecture and implementation details.
