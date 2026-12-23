# Safecast measurement analysis: capstone dossier

**Documentation baseline:** December 23, 2026. **Status:** proposed capstone-style framework for review; not a university-approved submission or a runtime validation.

Current: local measurement logs and scripts for citizen-science data workflows.

## Contents

1. [Proposal and problem statement](#proposal-and-problem-statement)
2. [Research and precedent](#research-and-precedent)
3. [Requirements and acceptance criteria](#requirements-and-acceptance-criteria)
4. [Architecture and system design](#architecture-and-system-design)
5. [Ethics, responsibility and sustainability](#ethics-responsibility-and-sustainability)
6. [Implementation and milestones](#implementation-and-milestones)
7. [Evaluation and evidence](#evaluation-and-evidence)
8. [Reflection and demonstration](#reflection-and-demonstration)

## Proposal and problem statement

Current: local measurement logs and scripts for citizen-science data workflows.

**Research question:** How can instrument readings be summarized reproducibly with units and provenance, without making unsupported health conclusions?

**Objective:** Validate measurement metadata, quality and aggregation with synthetic fixtures.

**Scope:** Document and evaluate existing artifacts or explicitly planned work. New functionality, deployments and academic submissions require a separate decision.

## Research and precedent

Use the repository artifacts below as primary project evidence. Distinguish design/learning notes from implemented code and test results. For the next research iteration, record author or organization, publication date, source, relevance, limitations and access date for each external source. Do not treat planned criteria or illustrative examples as measured evidence.

- [README.md](../../README.md)
- [scripts/api_check.py](../../scripts/api_check.py)
- [scripts/upload_bgeigie.py](../../scripts/upload_bgeigie.py)

## Requirements and acceptance criteria

- **CAP-01:** Record device/unit/timestamp metadata.
- **CAP-02:** Validate missing/invalid fields.
- **CAP-03:** Distinguish descriptive statistics from health interpretation.

These CAP labels are documentation-review criteria only, not replacements for existing requirement IDs. Keep a trace from each criterion to an artifact, test, or documented gap.

## Architecture and system design

The following is a conceptual evidence map for the project, not a claim of deployment. Components and transitions must be confirmed against the existing artifacts or marked as planned/historical.

```mermaid
flowchart TD
    N0["Instrument reading"] --> N1["Validate unit and time"]
    N1["Validate unit and time"] --> N2["Local data processing"]
    N2["Local data processing"] --> N3["Summary with uncertainty"]
    N3["Summary with uncertainty"]
```

**Design decision:** prefer explicit boundaries and traceable inputs/outputs over introducing unnecessary new components; review alternatives against the research question, requirements, effort and risk.

## Ethics, responsibility and sustainability

Avoid revealing sensitive location traces or uploading measurements without authorization. Do not infer individual health risk from this learning analysis.

Sustainability includes environmental impact (bounded resource use), social impact (equitable access, privacy and harm reduction), and institutional durability (maintainable code, traceable decisions and honest evidence). Review these dimensions alongside each requirement and keep a decision record when they conflict.

## Implementation and milestones

1. Inspect log format.
2. Create fictional readings.
3. Check units and quality flags.
4. Compare summary.
5. Document instrument limitations.

**Illustrative code example** — original teaching snippet, not a claim that the repository uses this exact code. It has not been executed for this documentation change.

```python
from statistics import median
# Fictional measurements in microsieverts per hour, not a risk assessment.
readings = [0.10, 0.12, 0.11]
summary = {'median_uSv_h': median(readings), 'n': len(readings)}
```

Use small reviewable changes with explicit tests; preserve the current implementation and applicable milestone and deployment restrictions.

## Evaluation and evidence

**Proposed acceptance targets / checks** (not test results): Synthetic median matches manual calculation; retain units and sample count; report missing values and calibration limitations. No uploads.

| Evidence to record | Current dossier status |
| --- | --- |
| Existing source baseline | Linked in research section |
| Test run, command, environment and commit | Not executed in this documentation pass |
| Measured results and exceptions | Pending an approved evaluation |
| Independent walkthrough and limitations | Pending review |

Record expected versus observed outcomes, test fixtures, date, and unresolved issues. Do not promote an unverified target to a verified result.

## Reflection and demonstration

Explain how measurement uncertainty and sampling affect interpretation; keep upload actions out of the demo.

After evaluation, record: what worked; what did not; which design choice changed and why; how ethical and sustainability constraints affected the result; what evidence supports the conclusion; and the next decision. A capstone is complete only when its claims and limitations can be independently explained.
