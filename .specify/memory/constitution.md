<!-- Sync Impact Report
Version change: 1.0.0 → 1.1.0
Modified principles:
  - P1 "Extensible Plugin Architecture" → expanded: AI analyzers
    explicitly included as pluggable components
  - P2 "Orthogonal Data Dimensions" → renamed "Modular & Orthogonal
    Metrics"; expanded with composable metric module requirement
  - P7 "LLM Provider Agnosticism" → renamed "Pluggable AI Analyzer
    Architecture"; expanded from LLM-provider switching to full
    AI analyzer plugin system with independent lifecycle
Added sections:
  - Principle 9 — Non-Invasive Analysis
  - Principle 10 — Git-History-Centric Data Source
  - Principle 11 — External Tool Integration
  - Technology Guidelines: new library rows (SonarQube, pydriller)
Removed sections: None
Templates requiring updates:
  - .specify/templates/plan-template.md ⚠ pending
  - .specify/templates/spec-template.md ⚠ pending
  - .specify/templates/tasks-template.md ⚠ pending
Follow-up TODOs: None
-->

# Code-Sight Project Constitution

**Version**: 1.1.0
**Ratification Date**: 2026-02-14
**Last Amended Date**: 2026-02-14

## Mission Statement

Code-Sight is a CLI tool that leverages Large Language Models to
perform non-invasive analysis of remote and local code repositories,
using Git history as the primary data source and static analysis
tools (e.g., SonarQube) as supplementary inputs. Results are
persisted into a time-series database for downstream data analysis
and visualization. The tool prioritizes extensibility, modular and
orthogonal metrics, pluggable AI analyzers, and reuse of proven
open-source frameworks and libraries.

## Scope

- **In Scope**: CLI interface, non-invasive Git-history-based
  analysis, LLM-driven pluggable AI analyzers, modular metric
  collectors, external static analysis tool integration (SonarQube
  etc.), time-series data storage, remote/local repo ingestion,
  extensible analysis pipeline.
- **Out of Scope**: Built-in data visualization UI (delegated to
  external tools such as Grafana), real-time IDE integration,
  proprietary LLM hosting, modification of target repositories.

---

## Principles

### Principle 1 — Extensible Plugin Architecture

All analysis metrics, data collection points, and AI analyzers
MUST be implemented as plugins conforming to well-defined
interfaces. Adding a new metric, collector, or AI analyzer MUST
NOT require modifying core pipeline code. The plugin system MUST
support discovery, registration, and lifecycle management of
plugins at runtime.

**Rationale**: Flexible, extensible analysis and data collection
is a core requirement. A unified plugin system ensures new metrics
and AI analyzers can be added, replaced, or composed without
regression risk to existing components.

### Principle 2 — Modular & Orthogonal Metrics

Collected metrics MUST be designed as independent, composable
modules. Each metric module MUST measure a distinct aspect (e.g.,
complexity, maintainability, coupling, documentation coverage,
test adequacy, security posture, dependency health, code churn).
Metric modules MUST be selectable and combinable via configuration
so users can assemble custom analysis profiles. Overlap between
metrics SHOULD be documented and justified.

**Rationale**: Modular metrics enable flexible combination for
different analysis scenarios. Orthogonal dimensions maximize
analytical value per data point and prevent redundant storage.
This addresses both "指标需要模块化以便灵活地组合" and "尽量多且
尽量正交".

### Principle 3 — Open-Source First

The project MUST prefer established open-source frameworks and
libraries over custom implementations. Vendored or custom code is
permitted only when no suitable open-source alternative exists or
when the alternative introduces unacceptable licensing constraints.

**Rationale**: Reduces maintenance burden, leverages community
testing, and aligns with the explicit requirement to "尽量使用现成
的开源框架和库".

### Principle 4 — Time-Series Native Storage

All metric results MUST be written to a time-series database (e.g.,
InfluxDB, TimescaleDB, QuestDB, or VictoriaMetrics) with proper
timestamps, tags, and fields. The storage layer MUST support
efficient range queries and downsampling for visualization tools.

**Rationale**: Time-series databases are purpose-built for the
temporal metric data this tool produces. Native TSDB storage enables
direct integration with visualization tools like Grafana without
ETL overhead.

### Principle 5 — CLI-First Interface

The primary user interface MUST be a command-line tool. All
functionality — including data collection, analysis execution,
metric configuration, and result export — MUST be accessible via
CLI commands and flags. The CLI MUST support both interactive and
non-interactive (CI/CD pipeline) usage patterns.

**Rationale**: CLI-first design enables automation, scripting, and
integration into existing development workflows. The explicit
requirement states "数据采集和分析过程需要CLI优先".

### Principle 6 — Multi-Source Repository Support

The tool MUST support analyzing both local filesystem repositories
and remote repositories (via URL). Repository access MUST be
abstracted behind a common interface so that adding new source types
(e.g., archive files, container images) requires only implementing
the source interface.

**Rationale**: Supporting remote and local repos is an explicit
requirement. Abstracting behind an interface follows the
extensibility principle.

### Principle 7 — Pluggable AI Analyzer Architecture

AI analyzers (including LLM-based analyzers) MUST be implemented
as plugins conforming to a dedicated analyzer interface. Each AI
analyzer plugin MUST:
- Declare its capabilities, required inputs, and output schema.
- Be independently installable, upgradable, and removable.
- Support switching between LLM providers (e.g., OpenAI, Anthropic,
  Ollama/LM Studio) via configuration without code changes.

The core system MUST NOT depend on any specific AI analyzer
implementation. Multiple AI analyzers MUST be composable within
a single analysis run.

**Rationale**: "AI分析器需要插件化以便拓展和切换" — pluggable AI
analyzers enable users to extend analysis capabilities, swap
providers, and compose multiple analyzers without modifying the
core system. This subsumes and extends the prior LLM-provider-
agnosticism requirement.

### Principle 8 — Structured & Observable Pipeline

The analysis pipeline MUST be structured as a series of composable
stages (source → parse → analyze → transform → store). Each stage
MUST emit structured logs and metrics about its own execution.
Pipeline errors MUST be recoverable where possible and clearly
reported where not.

**Rationale**: A structured pipeline enables independent testing,
debugging, and extension of each stage. Observability of the
pipeline itself is essential for a tool whose purpose is
observability of code.

### Principle 9 — Non-Invasive Analysis

The analysis process MUST NOT modify, write to, or create any
files within the target repository. All intermediate and output
data MUST be stored outside the target repository (in the tool's
own workspace, temp directories, or the configured TSDB). The tool
MUST operate in a read-only manner against the target codebase.

**Rationale**: "分析过程需要是非侵入式的" — non-invasive analysis
ensures the tool can be safely run against production repositories,
shared codebases, and CI environments without risk of unintended
side effects or pollution of the target repository.

### Principle 10 — Git-History-Centric Data Source

Git history MUST be the primary data source for analysis. The tool
MUST extract and analyze: commit history, diffs, branch topology,
author statistics, file change frequency, merge patterns, and tag
timelines. All time-series metrics MUST be anchored to Git commits
(via `commit_sha` and `author_date`) to enable temporal correlation.

**Rationale**: "以Git历史为主要的数据源" — Git history provides a
rich, structured, universally available record of code evolution
that enables temporal analysis without requiring runtime
instrumentation or build-time hooks.

### Principle 11 — External Tool Integration

The tool MUST support ingesting results from external static
analysis tools (e.g., SonarQube, ESLint, PMD, Checkstyle, Semgrep)
as supplementary data sources. External tool integration MUST be
implemented via an adapter interface so that adding support for a
new tool requires only implementing the adapter — not modifying
core code. Imported external data MUST be normalized into the
standard metric data model before storage.

**Rationale**: "辅以SonarQube等代码静态分析的结果" — leveraging
existing static analysis tools avoids reinventing mature analysis
capabilities and enriches the metric dataset with dimensions that
LLM-based analysis alone may not efficiently cover.

---

## Technology Guidelines

### Language & Runtime

- **Primary Language**: TypeScript (Node.js) or Python — to be
  decided during spec phase based on ecosystem fit.
- Preference for Python given its superior LLM library ecosystem
  (LangChain, LiteLLM, tree-sitter bindings) and Git analysis
  libraries (pydriller, GitPython) unless TypeScript offers
  compelling advantages for the CLI framework.

### Key Libraries (Candidates)

| Concern | Candidates |
|---|---|
| CLI Framework | Click, Typer (Python); Commander, Oclif (TS) |
| LLM Abstraction | LiteLLM, LangChain, OpenAI SDK |
| Code Parsing | tree-sitter, ast (Python), semgrep |
| Git Analysis | pydriller, GitPython, dulwich |
| Static Analysis | SonarQube API client, eslint, semgrep |
| TSDB Client | influxdb-client, psycopg (TimescaleDB) |
| Repo Access | GitPython, dulwich, isomorphic-git |
| Config | Pydantic Settings, dynaconf |
| Plugin System | pluggy, stevedore, entry_points |

### Data Model Conventions

- Every metric record MUST include: `timestamp`, `repo_id`,
  `commit_sha`, `metric_name`, `metric_value`, and a `tags` map.
- Tags MUST include at minimum: `language`, `file_path`,
  `analyzer_name`, `analyzer_version`, `data_source`.
- The `data_source` tag MUST indicate the origin: `git_history`,
  `llm_analysis`, `static_analysis:<tool_name>`, or `composite`.
- Metric names MUST follow the pattern:
  `<category>.<subcategory>.<measurement>`
  (e.g., `complexity.cyclomatic.avg`, `docs.coverage.ratio`,
  `git.churn.file_count`, `sonarqube.bugs.total`).

---

## Governance

### Amendment Procedure

1. Propose amendment via pull request modifying this file.
2. Amendment MUST include rationale and impact assessment.
3. Version bump follows semantic versioning:
   - **MAJOR**: Principle removal or incompatible redefinition.
   - **MINOR**: New principle or material expansion.
   - **PATCH**: Clarification, wording, or typo fix.

### Compliance Review

- Every spec and plan document MUST reference applicable
  constitution principles by number.
- Code reviews SHOULD verify adherence to stated principles.
- Quarterly review of metric orthogonality and plugin interface
  stability is RECOMMENDED.

### Versioning Policy

This constitution follows Semantic Versioning 2.0.0. The version
field at the top of this document is the source of truth.
