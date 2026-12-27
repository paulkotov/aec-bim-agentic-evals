# Spec-Driven Engineering Evals for BIM & Cast-in-Place Concrete

> **A spec-driven framework for building verifiable evaluation environments (Evals) for LLM and MCP agents in cast-in-place concrete construction and BIM.**

> **Status:** 🚧 Work in progress. This README describes the target design; see [Roadmap](#roadmap) for what is implemented.

## Overview

In structural engineering and Building Information Modeling (BIM), AI hallucinations are unacceptable. Standard LLM benchmarks do not measure whether an AI agent can safely operate within real-world physical, geometric, and regulatory constraints.

This project applies a **Specification-Driven Development (SDD)** methodology to create evaluation harnesses (**Evals**) for AI-integrated engineering environments. Building codes and project requirements are formalized into machine-readable specifications, BIM models are exposed to agents via the **Model Context Protocol (MCP)**, and the resulting model state is graded by deterministic verifiers.

### What is being evaluated

The unit under test is the **AI-integrated engineering environment**: an LLM agent combined with the MCP toolset it uses to operate on a BIM model. The harness supports two evaluation modes:

| Mode | Fixed | Varied | Question answered |
|------|-------|--------|-------------------|
| **Agent benchmark** | MCP tools, task set | Model / agent | Which agent performs engineering tasks most reliably? |
| **Environment benchmark** | Model(s), task set | MCP tool design, prompts, integration | Which tooling and integration lets agents succeed most often? |

### Use as a project template

This repository is designed as a **template** for future AEC projects. Each project creates its own copy (GitHub → *Use this template*), adds its project-specific specs and verifiers, and connects to the project's **Common Data Environment (CDE)**. See [CDE Integration](#cde-integration-planned).

## Core Architecture

```text
                 +-----------------------------+
                 |     Engineering Spec        |
                 |  (task + constraints, YAML) |
                 +-----------------------------+
                    | task prompt        | constraints
                    v                    |
+-----------------------+                |
|    LLM / AI Agent     |                |
| (Reasoning & Actions) |                |
+-----------------------+                |
           ^  |                          |
  results  |  | tool calls               |
           |  v                          |
+-----------------------+                |
|      MCP Server       |                |
|  (BIM / IFC Tools)    |                |
+-----------------------+                |
           ^  |                          |
           |  v                          v
+-----------------------+   final   +-----------------------------+
|   BIM Environment     |   IFC     | Deterministic Verifiers     |
| (sandboxed IFC model) | --------> | (geometry, code compliance, |
+-----------------------+   state   |  data integrity, pass/fail) |
                                    +-----------------------------+
```

The pipeline consists of six layers:

1. **Machine-Readable Specifications (`specs/`):** Translate building codes (e.g., EN 1992-1-1, ACI 318, SP 63.13330) and project requirements into strict, version-controlled schemas. Reusable code rules live in `specs/rules/`, the building project's own requirements in `specs/project/`, and eval tasks in `specs/tasks/`, which reference both by ID. Each constraint records its source (code clause or project requirement).
2. **BIM Environments (`environments/`):** Synthetic baseline IFC models (`environments/baselines/`) and CDE snapshots (`environments/snapshots/`). Every run starts from a fresh copy of an immutable baseline or snapshot.
3. **CDE Connectors (`src/aec_evals/connectors/`, planned):** Pull read-only snapshots of project data from a Common Data Environment. See [CDE Integration](#cde-integration-planned).
4. **MCP Server (`src/aec_evals/mcp_server/`):** Wraps a BIM engine into standardized MCP tools so agents can query, inspect, and modify 3D structural models. **IfcOpenShell** is the reference backend (headless, open source, reproducible). Revit API and Tekla Open API adapters are planned as optional backends; they require licensed, Windows-hosted applications and are not part of the reproducible core.
5. **Eval Runners (`src/aec_evals/runners/`):** Connect any MCP-compatible LLM to the sandbox, execute multi-step engineering tasks (e.g., rebar detailing, clash resolution, pour sequencing), and log full trajectories.
6. **Deterministic Verifiers (`src/aec_evals/verifiers/`):** Grading checks that compare the post-execution IFC state with the specification, without relying on subjective "LLM-as-a-Judge" scoring. Each verifier is tested against known-pass and known-fail fixtures in `tests/fixtures/`.

### Grading integrity

* The sandbox gives the agent only a working copy of the environment. Verifiers, reference solutions (`specs/tasks/*/reference/`), and test fixtures are never exposed to it.
* Grading uses **only the final IFC state** produced in the sandbox, never the agent's own claims about what it did.
* Verifiers are deterministic: the same IFC file always gets the same grade. Agent runs are stochastic, so each task runs N times and results are reported as pass@k / pass^k.

## Key Evaluation Domains

This benchmark targets critical workflows in **cast-in-place concrete** and **BIM**:

* **Reinforcement Detailing (Rebar):** Verifying nominal concrete cover (c_nom), lap lengths (l₀), design anchorage lengths (l_bd), bar spacing, and reinforcement ratios (ρ).
* **Geometric & Clash Validation:** Detecting spatial collisions between rebar (`IfcReinforcingBar`), embedded parts, MEP openings, and formwork (e.g., using IfcOpenShell's `ifcclash`).
* **Constructability & Sequencing:** Evaluating concrete pour zoning, construction joint placement, and curing schedule logic. Graded with rule-based checks on the IFC process model (`IfcTask`, `IfcRelSequence`) and element assignments. *Scope is limited to rules that can be checked deterministically.*
* **BIM Data Integrity:** Ensuring modified elements (`IfcSlab`, `IfcBeam`, `IfcColumn`, `IfcWall`, and other `IfcBuiltElement` subtypes in IFC4.3) keep correct material assignments (e.g., `C30/37`), property sets, base quantities (e.g., `Qto_SlabBaseQuantities`), and classification references, so that downstream 4D (schedule) and 5D (cost) workflows stay valid. Project information requirements are checked against IDS files.

## Repository Structure

```text
├── pyproject.toml              # Python package definition and dependencies
├── config/
│   └── project.yaml            # Per-project settings: codes, national annex, CDE endpoint, naming rules (no secrets)
├── specs/
│   ├── schema/                 # JSON Schema for rule and task files
│   ├── rules/                  # Reusable code rules, shared across projects
│   │   ├── en1992-1-1_2004/
│   │   ├── aci318/
│   │   └── sp63.13330/
│   ├── project/                # Requirements of the building project (edit per project)
│   │   ├── design-basis.yaml               # Structural design basis
│   │   ├── information-requirements.ids    # Required IFC data from the EIR (buildingSMART IDS)
│   │   ├── naming.yaml                     # File naming, status and revision codes from the BEP
│   │   └── deliverables.yaml               # Models, drawings, sheets, schedules per stage
│   └── tasks/                  # Project tasks, one folder per task
│       └── slab-rebar-cover-001/
│           ├── task.yaml       # Instruction, environment, constraints → rule IDs
│           └── reference/      # Reference solution (known-pass IFC); never shown to agents
├── environments/
│   ├── baselines/              # Synthetic IFC models (tracked with Git LFS)
│   └── snapshots/              # CDE snapshots (gitignored: confidential project data)
├── src/aec_evals/
│   ├── connectors/             # (planned) CDE connectors: openCDE, ACC, Trimble Connect…
│   ├── mcp_server/             # MCP tools for BIM inspection & manipulation
│   ├── runners/                # Trial execution, sandboxing, trajectory logging
│   └── verifiers/              # Deterministic checks, one per rule type
├── tests/
│   ├── fixtures/               # Known-pass / known-fail IFC models per check (Git LFS)
│   └── verifiers/              # Tests that prove each verifier grades correctly
├── docs/                       # How to write rules and tasks, how to adapt the template
└── results/                    # Metrics, pass@k scores, execution traces (gitignored)
```

**In a project made from this template**, you normally edit only `config/`, `specs/project/`, `specs/tasks/` and `environments/`, and add new rules to `specs/rules/`. The code under `src/aec_evals/` stays generic.

### Three kinds of specification

| Folder | Contains | Changes |
|---|---|---|
| `specs/rules/` | Building code rules (EN 1992-1-1, ACI 318, SP 63.13330) | Rarely; shared across projects |
| `specs/project/` | Requirements of the building project: design basis, EIR information requirements, BEP naming, delivery plan | Once per project |
| `specs/tasks/` | Eval tasks that reference rules and project requirements by ID | Per task |

Rules for project requirements:

* **Traceable:** every requirement has an ID (e.g. `PRJ-DB-103`) and a source: the document ID in the CDE and the clause.
* **Stricter wins:** project requirements may tighten code rules, never loosen them. Verifiers apply the stricter value and report a project value weaker than the code as a conflict.
* **No confidential originals in Git:** the EIR, BEP and specification documents stay in the CDE. Only the machine-readable extract is committed.
* **Open formats first:** IFC data requirements use buildingSMART [IDS](https://github.com/buildingSMART/IDS), checked with IfcOpenShell's `ifctester`.

## CDE Integration (planned)

In project use, the harness will connect to the project's **Common Data Environment** (as defined in ISO 19650) and check real project data, not only synthetic scenarios.

**Data in scope:**

* **Models:** IFC exports and native models converted to IFC (geometry, properties, quantities, classification).
* **Drawings:** 2D drafts and drawing files (e.g., PDF, DWG), checked for title block data, revisions, and consistency with the model.
* **Sheets & schedules:** Rebar schedules, bills of quantities, and other tabular deliverables, checked against model quantities.
* **Documents & metadata:** File naming conventions, ISO 19650 status codes (e.g., S0–S4, A1–An), revision codes, and required metadata fields.

**How it fits the pipeline:**

1. A connector in `src/aec_evals/connectors/` pulls a snapshot of the selected CDE containers into `environments/snapshots/` (read-only and versioned, so every run is reproducible). Snapshots are never committed to Git.
2. `specs/project/` holds the project's requirements (design basis, EIR information requirements as IDS, BEP naming rules, delivery plan); `config/project.yaml` holds the connection settings.
3. Agents work on the snapshot through the MCP server. Agents never write back to the CDE directly.
4. Verifiers grade the result. Findings can later be published back as issues (e.g., BCF topics) for human review.

**Target integrations:** buildingSMART openCDE APIs (Documents API, BCF API) as the vendor-neutral baseline, with optional adapters for commercial CDEs (e.g., Autodesk Construction Cloud, Trimble Connect, Bentley ProjectWise).

## Getting Started

> Setup instructions will be finalized with the first release. Planned requirements:

* Python 3.11+
* [Git LFS](https://git-lfs.com/) (for IFC models and fixtures)
* [IfcOpenShell](https://ifcopenshell.org/) (IFC4 / IFC4.3 support)
* An MCP-compatible LLM client and API key for the model under test

```bash
git clone https://github.com/paulkotov/aec-bim-agentic-evals.git
cd aec-bim-agentic-evals
git lfs install
pip install -e ".[dev]"
pytest                      # runs the verifier tests
```

## Example Workflow

### 1. Define the Specification

`specs/tasks/slab-rebar-cover-001/task.yaml`:

```yaml
task_id: "slab-rebar-cover-001"
domain: "cast-in-place-concrete"
standard:
  code: "EN 1992-1-1:2004"          # edition pinned; EN 1992-1-1:2023 uses Exposure Resistance Classes
  national_annex: "recommended values"

environment:
  ifc_schema: "IFC4"
  baseline_model: "environments/baselines/slab_001.ifc"
  target_element: "Slab-L02-01"     # IfcSlab, h = 200 mm, C30/37

instruction: >
  Add bottom reinforcement to slab Slab-L02-01 using B500B bars, Ø12 mm,
  in both directions. Satisfy all constraints below and do not modify
  any other element.

constraints:
  exposure_class: "XC4"
  structural_class: "S4"
  cover:
    rule: "en1992-1-1_2004/concrete-cover"
    c_min_dur_mm: 30                # EN 1992-1-1 Table 4.4N, XC4 / S4
    delta_c_dev_mm: 10              # EN 1992-1-1 4.4.1.3 (recommended)
    nominal_cover_mm: 40            # c_nom = c_min + Δc_dev
    source: "code"
  max_bar_spacing_mm:
    rule: "en1992-1-1_2004/slab-bar-spacing"
    requirement: "PRJ-DB-103"       # specs/project/design-basis.yaml
    value: 200                      # stricter than code limit 3h ≤ 400 mm (EN 1992-1-1 9.3.1.1)
    source: "project"
  allow_clashes: false
  preserve_unmodified_elements: true

tolerances:
  cover_mm: 0                       # cover below c_nom is a failure
  geometry_mm: 1
```

### 2. Run the Evaluation

```bash
# Start the BIM MCP server and run the task N times against a fresh copy of the baseline model
python -m aec_evals.runners.run_eval \
  --task specs/tasks/slab-rebar-cover-001/task.yaml \
  --model <model-id> \
  --trials 5 \
  --output results/slab-rebar-cover-001/
```

### 3. Deterministic Grading Output

```json
{
  "task_id": "slab-rebar-cover-001",
  "trial": 1,
  "status": "PASS",
  "checks": {
    "nominal_cover": { "required_mm": 40, "measured_min_mm": 42.5, "pass": true },
    "max_bar_spacing": { "required_mm": 200, "measured_max_mm": 150, "pass": true },
    "geometric_clashes": { "count": 0, "pass": true },
    "unmodified_elements_preserved": { "pass": true },
    "ifc_schema_valid": { "pass": true }
  },
  "telemetry": {
    "tool_calls_count": 6,
    "input_tokens": 18450,
    "output_tokens": 2310,
    "wall_time_s": 41.2
  }
}
```

## Metrics

| Metric | Definition |
|--------|------------|
| **Pass rate** | Fraction of trials where every check passes. |
| **pass@k** | Probability that at least one of k trials passes (capability). |
| **pass^k** | Probability that all k trials pass (reliability; key for safety-critical work). |
| **Check-level pass rate** | Pass rate per individual constraint, to locate failure modes. |
| **Tool calls / tokens / wall time** | Efficiency and cost of reaching a result. |

## Why Spec-Driven Evals?

* **Single source of truth:** The engineering spec is both the task constraint given to the agent and the basis of the verifier's assertions.
* **Traceability:** Every constraint links to a code clause or project requirement.
* **Reproducibility:** Every trial starts from an immutable IFC baseline, and verifiers produce the same grade for the same model state.
* **Model agnostic:** Any agent that supports the Model Context Protocol can be plugged in and benchmarked under the same conditions.

## Roadmap

- [ ] Spec schema (JSON Schema) and first rebar-cover task set
- [ ] Project requirements loader: design basis, IDS checks via `ifctester`, stricter-wins conflict reporting
- [ ] IfcOpenShell-based MCP server (inspect, query, create/modify reinforcement)
- [ ] Verifiers: cover, spacing, clashes, schema validity, element preservation
- [ ] Eval runner with trajectory logging and pass@k / pass^k reporting
- [ ] Additional domains: lap/anchorage lengths, openings, pour sequencing
- [ ] Additional codes: ACI 318, SP 63.13330
- [ ] Optional Revit / Tekla backends
- [ ] Template setup: project config file, placeholder specs, documented customization steps
- [ ] CDE connectors: openCDE Documents API and BCF API, then commercial CDE adapters
- [ ] Checks for drawings, sheets, and schedules, plus ISO 19650 naming and metadata checks

## License

MIT License (see `LICENSE`).
