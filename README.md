# CosmoGenics Terms-Proposal: A Self-Correcting Multi-Agent AI Pipeline

A four-agent AI system that automates a real Sales-Director scenario-planning
task — drawn from [GDPval](https://openai.com/index/gdpval/), OpenAI's public
benchmark of economically valuable, real-world professional tasks — while
architecturally eliminating the two failure modes that make LLM output
untrustworthy in a business context: silent arithmetic errors and schema drift.

`Python` · `Claude` · `Pydantic` · `openpyxl`

---

## Contents

- [The Problem](#the-problem)
- [Architecture](#architecture)
- [Results](#results)
- [What the Self-Correction Loop Actually Caught](#what-the-self-correction-loop-actually-caught)
- [Design Decisions Worth Knowing About](#design-decisions-worth-knowing-about)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Running This Project](#running-this-project)
- [Team](#team)

## The Problem

Acting as the Senior Director of Sales for a mid-sized cosmetics brand
(CosmoGenics, a fictional company from the GDPval task set), the task is to
design commercial terms for a new 20-store retail account — balancing brand
profitability against the retailer's cash-flow needs, while leveraging their
social media reach to justify a marketing allowance. This is exactly the kind
of task where an LLM's fluency is a liability: a wrong number stated
confidently is far more dangerous than an obviously-broken one.

## Architecture

Four agents, each with a narrow, verifiable responsibility — deliberately
*not* one LLM asked to do everything:

| Agent | Role | Uses an LLM? |
|---|---|---|
| 1. Data Ingester | Reads the GDPval reference workbook, locates data by label (resilient to layout shifts), validates Q1–Q4 sums against the reported total | No |
| 2. Scenario Builder | Chain-of-Thought prompted to build 3 differentiated terms scenarios (margin × payment terms × marketing allowance) | Yes — Claude Opus 4.7 |
| 3. Quality Verifier | Recomputes every figure independently to $0.01 tolerance; scores output against a 22-sub-criterion, 100-point rubric | No (deterministic Python) |
| 4. Excel Compiler | Renders the final 4-sheet workbook with native formulas (not hardcoded values), a conditional-formatting heat-map, and an embedded chart | No |

All inter-agent data flows through **Pydantic-typed contracts**, so a
malformed LLM response is caught immediately rather than silently propagating
downstream. Two feedback loops keep the LLM's imperfection from becoming the
user's problem:

- **Inner loop** (Agent 2 self-correction): schema validation errors are fed
  back into the next prompt, up to 5 attempts.
- **Outer loop** (Agent 3 → Agent 2): arithmetic deviations or a rubric score
  below 85/100 trigger a full regeneration with the specific errors attached.

The pipeline also runs fully offline via deterministic fallbacks when no API
key is set — useful for reproducing the exact numerical output without
incurring API cost or non-determinism.

## Results

The captured run converged in 3 attempts:

| Attempt | Schema errors | What Claude got wrong |
|---|---|---|
| 1 | 18 | Wrong field names, percentages as strings (`'40%'`), period labels (`'Q1 2026'` vs `'Q1'`) |
| 2 | 15 | Most fields fixed; quarter literals still drifting |
| 3 | 0 | Fully valid `ScenarioSet` |

Final rubric score: **100/100** (Correctness 25/25, Completeness 20/20,
Clarity 15/15, Format 20/20, Usefulness 20/20).

**Recommendation: Scenario B** — 45% retailer margin, Net 60 payment terms,
4% marketing allowance, delivering **$130,050 total net wholesale revenue**.
The trade-off against the shorter-terms Scenario A is explicit and
quantified: ~$15,300 less revenue and a 30-day longer DSO, justified by
locking in a high-growth account without causing it liquidity strain.

## What the Self-Correction Loop Actually Caught

The clearest evidence that the architecture works isn't the 100/100 score —
it's the pattern *underneath* it. Claude's first attempt failed with 18
schema violations, mostly because it defaulted to natural-language field
names (`'scenario'`) over the programmatic ones the schema required
(`'name'`), and represented percentages and period labels in human-readable
rather than machine-parseable form. This is a completely unsurprising way for
an LLM to fail — and exactly the reason to architect for the failure rather
than assume it away with a longer prompt. A stress test (Section 9 of the
notebook) deliberately injects a bad scenario to confirm the outer loop
actually rejects it rather than rubber-stamping whatever comes back.

## Design Decisions Worth Knowing About

- **Agent 4 is deliberately not an LLM.** Having Claude generate `.xlsx`
  bytes directly would introduce an entire class of failure (corrupt binary
  files) for no benefit — `openpyxl` renders the verified data deterministically.
- **The verifier is split into `precheck()` and `verify()`.** Arithmetic
  checks gate the compile step (fast, cheap); the full 22-criterion rubric —
  which introspects the actual `.xlsx` for chart presence, formula counts,
  and formatting rules — runs *after* compilation, against the real
  deliverable rather than an LLM's description of it.
- **No RAG.** The bottleneck here is structured reasoning on a single bespoke
  input, not knowledge retrieval — adding a retrieval layer would have been
  complexity without a corresponding problem to solve. (Documented as a
  natural next step if the working-capital and margin-benchmark assumptions
  needed grounding in live external data.)
- **API key handling:** reads from an environment variable with an explicit
  placeholder in the setup cell, and the pipeline still runs — via
  deterministic fallback — with no key set at all.

## Tech Stack

| Category | Tools |
|---|---|
| LLM | Anthropic Claude (Opus 4.7), Chain-of-Thought prompting |
| Data contracts | Pydantic |
| Spreadsheet generation | openpyxl (native formulas, conditional formatting, embedded charts) |
| Data handling | pandas |

## Project Structure

```
├── cosmogenics_agent_pipeline.ipynb    Full 4-agent pipeline, orchestrator, and stress test
├── sales_and_shipment_reference.xlsx    GDPval task input data
├── CosmoGenics_Scenario_Analysis.xlsx   Agent 4's compiled output deliverable
└── pipeline_run_log.md                  Markdown audit trail from the captured run
```

## Running This Project

```bash
pip install pandas openpyxl pydantic anthropic
```

Set `ANTHROPIC_API_KEY` as an environment variable to run Agents 2 and 3
against the live Claude API, or leave it unset to exercise the deterministic
fallback path (identical numerical output, no API calls). Then run
`cosmogenics_agent_pipeline.ipynb` top to bottom — `sales_and_shipment_reference.xlsx`
must be in the same folder.

## Team

Built by a 5-person team as part of an MSc Business Analytics group project
on generative AI applications. [Describe your specific contribution here —
e.g. "I designed the Agent 3 rubric-scoring logic" or "I built the Excel
Compiler's formula and chart generation."]
