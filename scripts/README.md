# scripts

Command-line entry points, not part of the running service. Each one wires the same ports and use cases as the API.
Run them from the repository root with the project `.venv` (usage is in each file's docstring).

## Contents

| Script | Role |
|---|---|
| `download_faers.py` | FAERS manifest and download of the newest quarters (`--latest`, `--parts-per-quarter`) |
| `download_raw.py` | Saves raw openFDA pages (shortages, NDC, labels, recalls) to `data/raw` |
| `build_clean_dataset.py` | Builds `data/clean/*.jsonl` from the raw files and the FAERS partitions (names, signals) |
| `refresh_dataset.py` | Improves an existing `data/clean` without a full rebuild (brand names, missing labels, signals) |
| `seed_databases.py` | Loads `data/clean` into MongoDB through the ports (safe to re-run) |
| `create_admin.py` | Creates the first administrator, or `--promote` an account (admins cannot be created from the web) |
| `check_cluster.py` | End-to-end check of the Docker cluster: serving, both databases, change stream, failover |
| `benchmark_indexes.py` | `explain()` of the main queries with and without their index |
| `benchmark_cluster.py` | Read/write performance, staleness and failover tests on the MongoDB and Redis clusters (`docs/cap-theorem.md`) |
