# Changelog

All notable changes to `python-agent` (**Python Agent**) are documented in this file.

## 1.0.0

- Initial baseline release of **Python Agent** (`python-agent`).
- Configured **General Python Developer** persona (`PROMPT.md`) for strictly typed Python 3.11+ applications, FastAPI/Django APIs, CLI automation scripts, data pipelines, and `pytest` suites.
- Set execution profile to `write` mode (`coding` model tier, `auto` policy) with `code_patch` handoff contract and static skill `root-cause-debugger`.
- Enforced Layer-A file access policy restricting writes to `**/*.py`, `pyproject.toml`, `requirements*.txt`, `pytest.ini`, `setup.py`, `setup.cfg`, and `alembic/**` while blocking DevOps/IaC paths.
