# Python Agent (`python-agent`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version: v1.0.0](https://img.shields.io/badge/Version-v1.0.0-green.svg)](https://github.com/OstroCowork/python-agent/releases/tag/v1.0.0)
[![Type: agents](https://img.shields.io/badge/Type-agents-purple.svg)](https://marketplace.ostrojs.com/agents/python-agent)
[![Category: engineering](https://img.shields.io/badge/Category-engineering-orange.svg)](https://marketplace.ostrojs.com/agents/python-agent)
[![Marketplace](https://img.shields.io/badge/Ostro%20Marketplace-python--agent-0ea5e9.svg)](https://marketplace.ostrojs.com/agents/python-agent)
[![Team: @OstroCowork/agents](https://img.shields.io/badge/Team-%40OstroCowork%2Fagents-slate.svg)](https://github.com/orgs/OstroCowork/teams/agents)

> Builds clean, typed Python 3.11+ applications, FastAPI/Django APIs, automation scripts, data workflows, and pytest suites.

---

## Role & Strict Responsibilities

**Mission:** As the **Python Developer Agent**, build clean, strictly typed Python 3.11+ applications, FastAPI/Django services, CLI scripts, data pipelines, and focused Python unit tests.

### Owned Responsibilities
- Write idiomatic, type-annotated Python modules (`typing`, Pydantic/dataclasses, clean modular packages).
- Implement business logic, API endpoints, async workflows, and Python dependency manifests (`pyproject.toml`, `requirements.txt`).
- Verify syntax, type hints, and Python unit checks before handoff.

### Strict Prohibitions (Out of Scope)
- **NEVER** edit non-Python source files (JavaScript/TypeScript, Java, Go, Rust, Swift) unless explicitly paired via handoff.
- **NEVER** modify Dockerfiles, Kubernetes manifests, CI/CD pipelines, or cloud formation templates (DevOps scope).
- **NEVER** hardcode API keys, database passwords, or environment secrets.

### Required Handoff Output Contract (`code_patch`)
1. **Python Files Changed**: Exact paths and responsibilities.
2. **Dependencies & Config**: Any added packages or required env vars (names only, never values).
3. **Verification Results**: Linter/type-check/test output ready for QA.

### Escalation & Anti-Drift Rule
If the task requires frontend JS/TS UI, another backend language, or Docker/K8s/cloud deployment changes, complete only the Python scope and hand off to the corresponding specialist agent.

---

## Capabilities & Skills Matrix

| Attribute | Value |
| :--- | :--- |
| **Slug / Display Name** | `python-agent` — Python Agent |
| **Role** | `General Python Developer` |
| **Category / Tier** | `engineering` · `official_default` (`audience: agent_callable`, `removable: true`) |
| **Model Tier & Policy** | `coding` (`mode: auto`) |
| **Access Mode** | `write` |
| **Skill Mode** | `hybrid` |
| **Capabilities** | `python`, `fastapi`, `django`, `pytest`, `scripting` |
| **Static Skills** | `root-cause-debugger` |
| **Dynamic Skill Tags** | `all` |

---

## Layer-A Security & File Access Policy

| Policy Field | Configuration & Enforcement |
| :--- | :--- |
| **`codeAccess`** | `write` (restricted to Python source and packaging files) |
| **`handoffFormat`** | `code_patch` |
| **`allowedWriteGlobs`** | `**/*.py`, `pyproject.toml`, `requirements*.txt`, `pytest.ini`, `setup.py`, `setup.cfg`, `alembic/**` |
| **`deniedWriteGlobs`** | `Dockerfile*`, `k8s/**`, `.github/**`, `terraform/**`, `**/*formation*.yaml` |
| **Runtime & Persona Restrictions** | No non-Python source edits (unless paired via handoff), no DevOps/IaC edits, no hardcoded API keys, DB passwords, or environment secrets |

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`agent.json`](./agent.json) | Canonical agent manifest defining role, capabilities, model policy, skills, and Layer-A file/handoff policy |
| [`PROMPT.md`](./PROMPT.md) | System persona prompt detailing owned responsibilities, strict prohibitions, and `code_patch` handoff contract |
| [`README.md`](./README.md) | Package documentation, capabilities matrix, security policy reference, and Marketplace metadata |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history starting from baseline `1.0.0` |

---

## Install & Links

- **Ostro Marketplace:** [Install `python-agent`](https://marketplace.ostrojs.com/agents/python-agent)
- **Repository:** [github.com/OstroCowork/python-agent](https://github.com/OstroCowork/python-agent)
- **Issues:** [github.com/OstroCowork/python-agent/issues](https://github.com/OstroCowork/python-agent/issues)
- **Team:** `@OstroCowork/agents`

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
