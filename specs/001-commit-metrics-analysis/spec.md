# Feature Specification: LLM-Based Commit Metrics Analysis

**Feature Branch**: `001-commit-metrics-analysis`
**Created**: 2026-02-14
**Status**: Draft
**Constitution Refs**: P1, P2, P5, P7, P9, P10, P11

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Analyze All Commits in a Local Repository (Priority: P1)

A team lead wants to understand the commit quality and contributor
behavior patterns across their project. They point code-sight at a
local Git repository, specify an OpenAI-compatible LLM endpoint in
the configuration file, and run a single CLI command. The tool
iterates through every commit, sends structured prompts to the LLM,
and writes per-commit metric results to the configured time-series
database. The lead then opens Grafana to explore dashboards showing
contributor behavior trends, code quality evolution, and
collaboration health over time.

**Why this priority**: This is the core value proposition — without
the ability to analyze commits and persist metrics, no other feature
delivers value.

**Independent Test**: Can be fully tested by running the CLI against
any local Git repository with at least 10 commits and verifying that
metric records appear in the time-series database with correct
schema and non-null values for all required fields.

**Acceptance Scenarios**:

1. **Given** a local Git repository with 50 commits and a valid LLM
   configuration, **When** the user runs the analyze command,
   **Then** the system produces metric records for each commit across
   all configured metric categories (behavioral, code quality,
   collaboration) and writes them to the TSDB.
2. **Given** a repository that has already been partially analyzed,
   **When** the user re-runs the analyze command, **Then** the system
   resumes from the last unanalyzed commit (incremental analysis)
   without duplicating existing records.
3. **Given** a commit that touches only non-code files (e.g.,
   README, images), **When** the system analyzes that commit,
   **Then** it correctly classifies the commit type and produces
   appropriate metrics (some code-quality metrics may be marked N/A).

---

### User Story 2 - Configure Metric Modules and Analysis Profiles (Priority: P2)

A developer wants to run only code-quality metrics (skipping
behavioral and collaboration metrics) for a quick check. They edit
the configuration file to enable/disable specific metric modules and
re-run the analysis. Only the selected metrics are computed and
stored.

**Why this priority**: Modular metric selection is essential for
flexibility and performance — users should not be forced to compute
all metrics every time.

**Independent Test**: Can be tested by configuring two different
metric profiles and verifying that each run produces only the
metrics specified in the active profile.

**Acceptance Scenarios**:

1. **Given** a configuration file with only the "code_quality"
   metric module enabled, **When** the user runs the analyze command,
   **Then** only code-quality metrics (duplication ratio, structural
   size, test-to-code ratio, security score) are computed and stored.
2. **Given** a configuration file with all metric modules enabled,
   **When** the user runs the analyze command, **Then** metrics from
   all three categories (behavioral, code quality, collaboration)
   are computed and stored.
3. **Given** an invalid metric module name in the configuration,
   **When** the user runs the analyze command, **Then** the system
   reports a clear error identifying the invalid module and exits
   without partial writes.

---

### User Story 3 - Switch or Configure LLM Provider (Priority: P3)

A user wants to use a local Ollama instance instead of a remote
OpenAI-compatible API. They update the LLM endpoint, model name,
and authentication settings in the configuration file and re-run
the analysis. The system uses the new provider transparently.

**Why this priority**: LLM provider flexibility is important for
cost control and privacy, but the system works with any single
provider — switching is a configuration concern, not a functional
blocker.

**Independent Test**: Can be tested by running the same analysis
against the same repository with two different LLM configurations
and verifying both produce valid metric records.

**Acceptance Scenarios**:

1. **Given** a configuration pointing to a local Ollama endpoint,
   **When** the user runs the analyze command, **Then** the system
   successfully communicates with Ollama and produces metric records.
2. **Given** a configuration with an unreachable LLM endpoint,
   **When** the user runs the analyze command, **Then** the system
   reports a connection error with the endpoint URL and retries
   according to the configured retry policy before failing.

---

### User Story 4 - Per-Author Commit Metrics Aggregation (Priority: P3)

A team lead wants to view aggregated metrics per contributor to
identify coaching opportunities. After running the per-commit
analysis, they use the CLI to query aggregated metrics grouped by
author over a specified time range.

**Why this priority**: Aggregation is a read-path feature that
depends on the write-path (P1) being complete. It adds significant
analytical value but is not required for initial data collection.

**Independent Test**: Can be tested by running analysis on a
multi-author repository and querying aggregated metrics, verifying
correct grouping and statistical summaries.

**Acceptance Scenarios**:

1. **Given** a repository with commits from 5 different authors
   that has been fully analyzed, **When** the user queries
   per-author metrics for the last 30 days, **Then** the system
   returns aggregated metrics (mean, median, trend) for each author
   across all enabled metric categories.

---

### Edge Cases

- What happens when a commit has an empty diff (e.g., merge commit
  with no conflict resolution)? The system MUST still record the
  commit with appropriate metadata and mark diff-dependent metrics
  as N/A.
- What happens when the LLM returns malformed or unparseable output
  for a commit? The system MUST log the raw response, mark that
  commit's metrics as "analysis_failed", and continue to the next
  commit without aborting the run.
- What happens when the TSDB is unreachable mid-run? The system
  MUST buffer pending writes and retry with exponential backoff.
  If the TSDB remains unreachable after the configured retry limit,
  the system MUST persist buffered records to a local fallback file
  and report the failure.
- What happens when a repository has 100,000+ commits? The system
  MUST support configurable commit range filters (date range, branch,
  author) and batch processing to avoid unbounded memory usage and
  LLM API rate limits.
- What happens when the configuration file is missing or malformed?
  The system MUST report a clear validation error listing all
  missing required fields and exit with a non-zero status code.

## Requirements *(mandatory)*

### Functional Requirements

#### Configuration & Setup

- **FR-001**: System MUST read all configuration from a file
  (YAML or TOML format) including: LLM endpoint URL, model name,
  authentication credentials, TSDB connection parameters, enabled
  metric modules, and analysis options (commit range, batch size,
  retry policy).
- **FR-002**: System MUST validate the configuration file at
  startup and report all validation errors before beginning
  analysis.
- **FR-003**: System MUST support OpenAI-compatible API endpoints
  as the LLM interface (covering OpenAI, Azure OpenAI, Ollama,
  LM Studio, vLLM, and any other compatible provider).

#### Git History Analysis (Constitution P10)

- **FR-004**: System MUST read the Git history of a specified local
  repository without modifying any files in the repository
  (Constitution P9).
- **FR-005**: System MUST extract from each commit: SHA, author
  name, author email, author date, committer date, commit message,
  parent SHAs, branch refs, and the full diff (added/removed lines
  per file).
- **FR-006**: System MUST support filtering commits by: date range,
  branch name, author, and path glob patterns.
- **FR-007**: System MUST support incremental analysis — detecting
  which commits have already been analyzed and skipping them on
  subsequent runs.

#### Metric Framework (Constitution P1, P2)

- **FR-008**: System MUST implement a metric module interface that
  allows each metric category to be independently developed,
  registered, enabled/disabled, and composed.
- **FR-009**: System MUST provide the following built-in metric
  modules organized in a MECE (Mutually Exclusive, Collectively
  Exhaustive) taxonomy:

  **Category A — Behavioral Metrics** (commit-level intent and
  practice patterns):
  - `behavior.commit_type`: Classification of commit intent
    (feature, bugfix, refactor, docs, test, chore, style, perf)
    based on the CONVENTIONAL COMMITS standard and diff analysis.
  - `behavior.refactoring_ratio`: Proportion of the diff that
    constitutes refactoring vs. net-new functionality, referencing
    Fowler's refactoring catalog patterns.
  - `behavior.convention_adherence`: Degree to which the commit
    follows the repository's existing coding conventions (naming,
    formatting, file organization), scored 0.0–1.0.
  - `behavior.commit_granularity`: Assessment of whether the commit
    is atomic (single logical change) vs. mixed (multiple unrelated
    changes), based on the SINGLE RESPONSIBILITY PRINCIPLE applied
    to commits. Scored as: atomic, moderate, mixed.
  - `behavior.message_quality`: Commit message quality scored
    against Conventional Commits format, clarity, and
    informativeness (0.0–1.0).

  **Category B — Code Quality Metrics** (structural and
  correctness properties of the changed code):
  - `quality.duplication_ratio`: Estimated ratio of duplicated or
    near-duplicated code blocks introduced in the diff, referencing
    the DRY principle and clone detection theory.
  - `quality.structural_size`: Size and structural impact of the
    change measured by: lines added, lines removed, files touched,
    functions/methods added or modified. Contextualized against
    repository averages.
  - `quality.test_code_ratio`: Ratio of test code changes to
    production code changes in the commit, referencing the TEST
    PYRAMID model (unit > integration > e2e).
  - `quality.security_score`: Assessment of security implications
    of the change: introduction of known vulnerability patterns,
    hardcoded secrets, unsafe API usage, input validation gaps.
    References OWASP Top 10 and CWE categories.
  - `quality.error_handling`: Quality of error handling in changed
    code: proper exception handling, error propagation, logging of
    failure states. Scored 0.0–1.0.

  **Category C — Collaboration Metrics** (how well the code
  supports team collaboration):
  - `collaboration.readability`: How readable and self-documenting
    the changed code is: naming clarity, function length, nesting
    depth, comment quality. References Robert C. Martin's Clean
    Code principles.
  - `collaboration.maintainability`: Ease of future modification:
    coupling, cohesion, abstraction level, dependency clarity.
    References the MAINTAINABILITY INDEX model and SOLID principles.
  - `collaboration.complexity`: Cyclomatic and cognitive complexity
    of changed code. References McCabe's cyclomatic complexity and
    SonarSource's cognitive complexity model.

- **FR-010**: Each metric module MUST produce a structured result
  containing: a numeric score (where applicable), a categorical
  label (where applicable), a confidence level (0.0–1.0), and a
  brief textual rationale generated by the LLM.

#### AI Analyzer Plugin System (Constitution P7)

- **FR-011**: System MUST implement an AI analyzer plugin interface
  that decouples the analysis logic from the core pipeline. Each
  analyzer plugin MUST declare: its name, version, supported metric
  categories, required input schema, and output schema.
- **FR-012**: The default built-in analyzer MUST use OpenAI-
  compatible chat completion API with structured output (JSON mode)
  to evaluate commits against the metric taxonomy.
- **FR-013**: System MUST support registering multiple AI analyzer
  plugins and routing specific metric categories to specific
  analyzers.

#### Data Storage (Constitution P4)

- **FR-014**: System MUST write all metric results to a configured
  time-series database with the following record schema:
  - `timestamp` (commit author date)
  - `repo_id` (repository identifier)
  - `commit_sha`
  - `author_name`, `author_email`
  - `metric_name` (following `<category>.<metric>` pattern)
  - `metric_value` (numeric score)
  - `metric_label` (categorical classification, if applicable)
  - `confidence` (0.0–1.0)
  - `rationale` (LLM-generated text explanation)
  - Tags: `language`, `analyzer_name`, `analyzer_version`,
    `data_source`, `branch`
- **FR-015**: The metric database schema MUST support different
  value types per metric: numeric scores, categorical labels,
  ratios, counts, and free-text rationale — without requiring
  schema changes when new metrics are added.
- **FR-016**: System MUST support at least one TSDB backend
  (InfluxDB recommended as default) with the storage layer
  abstracted behind an interface to allow future backend additions.

#### CLI Interface (Constitution P5)

- **FR-017**: System MUST provide a CLI command to run analysis:
  `code-sight analyze <repo-path> [--config <path>] [--since <date>]
  [--until <date>] [--branch <name>] [--author <pattern>]
  [--profile <name>] [--dry-run]`.
- **FR-018**: System MUST provide a CLI command to validate
  configuration: `code-sight config validate [--config <path>]`.
- **FR-019**: System MUST provide a CLI command to list available
  metric modules and their status:
  `code-sight metrics list [--config <path>]`.
- **FR-020**: System MUST output structured progress information
  during analysis: current commit number / total, estimated time
  remaining, and any per-commit warnings.

### Key Entities *(include if feature involves data)*

- **Repository**: A local Git repository identified by filesystem
  path. Key attributes: repo_id (derived from remote URL or path),
  default branch, total commit count.
- **Commit**: A single Git commit. Key attributes: SHA, author,
  date, message, parent SHAs, diff stats, file list.
- **MetricModule**: A pluggable unit of analysis that computes one
  or more related metrics for a commit. Key attributes: name,
  category (behavioral / quality / collaboration), version, enabled
  status.
- **MetricRecord**: A single metric measurement for a single
  commit. Key attributes: metric_name, metric_value, metric_label,
  confidence, rationale, timestamp, tags.
- **AIAnalyzer**: A pluggable component that performs LLM-based
  analysis. Key attributes: name, version, supported metrics,
  LLM provider configuration.
- **AnalysisProfile**: A named configuration preset that specifies
  which metric modules to enable and which AI analyzers to use.
  Key attributes: profile name, enabled modules list, analyzer
  routing rules.

## Metric Taxonomy Reference

The metric taxonomy is grounded in established software engineering
measurement frameworks:

| Framework / Theory | Metrics Influenced |
|---|---|
| Conventional Commits | `behavior.commit_type`, `behavior.message_quality` |
| Fowler's Refactoring Catalog | `behavior.refactoring_ratio` |
| Single Responsibility Principle | `behavior.commit_granularity` |
| DRY Principle / Clone Detection | `quality.duplication_ratio` |
| Test Pyramid (Cohn) | `quality.test_code_ratio` |
| OWASP Top 10 / CWE | `quality.security_score` |
| Clean Code (R.C. Martin) | `collaboration.readability` |
| SOLID Principles | `collaboration.maintainability` |
| McCabe Cyclomatic Complexity | `collaboration.complexity` |
| SonarSource Cognitive Complexity | `collaboration.complexity` |
| Maintainability Index (SEI) | `collaboration.maintainability` |

## Assumptions

- The target repository uses Git as its version control system.
  Non-Git repositories are out of scope for this feature.
- The LLM is capable of understanding code diffs and producing
  structured JSON output. Model quality directly affects metric
  accuracy; this is documented but not mitigated by the tool.
- The user has network access to the configured LLM endpoint
  (or runs a local model).
- The user has a running TSDB instance and provides valid
  connection parameters in the configuration file.
- Commit analysis is performed sequentially (one commit at a time)
  in the initial implementation. Parallel analysis is a future
  optimization.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The system successfully analyzes 100% of commits in
  a test repository (≥100 commits) and writes valid metric records
  for each commit to the TSDB, with zero data loss.
- **SC-002**: Each metric record contains all required fields
  (metric_value, confidence, rationale) with non-null values and
  confidence scores averaging ≥0.7 across all metrics.
- **SC-003**: Incremental re-analysis of a previously analyzed
  repository completes in under 10 seconds for the "already
  analyzed" detection phase (excluding new commits).
- **SC-004**: A user with no prior experience can install the tool,
  configure it, and run their first analysis within 15 minutes
  using only the documentation and CLI help output.
- **SC-005**: Enabling/disabling a metric module via configuration
  correctly includes/excludes that module's metrics from the
  analysis output, with no side effects on other modules.
- **SC-006**: Switching LLM provider via configuration (e.g., from
  OpenAI to Ollama) requires changing only endpoint/model fields —
  no code changes, no metric schema changes.
