# shun
Independent research and development portfolio
# Aegis // DUO

**A local-first testbed for reliable human–AI collaboration**

Aegis // DUO studies whether an AI assistant can make better decisions about evidence, uncertainty, and verification within a limited compute budget. The project combines a historical local model pipeline with a separate desktop prototype for visible task state and user confirmation.

| Read | What it covers |
| --- | --- |
| [Research report](reports/RESEARCH_REPORT.md) | Research questions, engineering evidence, limitations, and the next study |
| [Evaluation results](evaluation/RESULTS.md) | Historical comparisons, audit results, and Linux avatar measurements |
| [Roadmap](ROADMAP.md) | Experiment design and desktop integration milestones |
| [Desktop demo](demo/README.md) | The avatar's local sample-task workflow and capture notes |

## Research question

Can a solver and a reviewer sharing one model improve answer reliability over a single pass when they have the same overall token budget? The review role is prompted to examine the answer and its support. Reference validation and deterministic calculation checks address specific errors outside the model. The user retains approval authority where an action requires confirmation.

## System architecture

The diagram shows logical components documented across the prototypes. The audit path represents a review capability, including manually triggered audit in earlier versions. The dotted connection shows the planned integration of inference with the desktop redesign.

```mermaid
flowchart LR
    subgraph Historical[Prototype 01–07 local assistant]
        Request[User request] --> Solver[Solver role]
        Solver -->|Draft| Review[Reviewer role / audit]
        Solver -->|Inference| Model[Shared local language model]
        Review -->|Inference| Model
        Solver -->|Draft| Checks[Application checks]
        Review -->|Audit findings| Checks
        Checks --> Output[Answer and review information]
        Request --> Store[(Local SQLite history)]
        Output --> Store
    end
    subgraph Desktop[Desktop redesign]
        Mock[Local sample task] --> State[Task state]
        State --> Overlay[Persistent desktop overlay]
        Overlay --> Panel[Click to open details]
    end
    Output -.->|Planned inference connection| State
```

The solver and reviewer are roles defined by prompts over one local model. The prototype series explored structured review, evidence handling, calculation validation, and partial-response retention. The Windows redesign runs a local mock task independently of the historical chat pipeline.

## Development history

| Phase | Documented implementation or experiment |
| --- | --- |
| Prototype 01–03.1 | Role-separated chat, local inference, SQLite conversation storage, manual audit, and reference-ID validation |
| Prototype 04–05 | Neutral audit, versioned evidence, and experiments with multi-step reasoning and experience reuse |
| Prototype 06–07 | Calculation checks, token-budget diagnostics, structured audit, and partial-response retention |
| Nov. 29 desktop prototype | Startup and visible mock completion reported on Windows. Interaction tests and resource measurements reported on Linux. |
| Dec. 1 desktop handoff | Two avatars share a task state and result panel. The reference build includes a Windows window-order correction. The handoff records that the overlay stayed in front in the reported editor scenario. |

## Evaluation snapshot

| Condition | Correct / 100 | Unsupported wrong choices / 100 | Unnecessary refusals / 50 answerable |
| --- | ---: | ---: | ---: |
| Qwen baseline | **81** | 7 | 12 |
| Prototype 06-style prompt | 69 | 15 | 16 |
| Prototype 07-style prompt | 76 | 12 | 12 |
| Retrieval + fixed calculation (comparison runner) | 67 | 24 | 9 |

The Qwen baseline led on this internal synthetic set. The retrieval/calculation condition produced the fewest unnecessary refusals and the most unsupported wrong choices. The comparison runner exercised a specific experimental condition, while end-to-end chat quality remains unmeasured in this comparison. The archived Prototype 07 regression suite separately reported **140 passing tests** for software behavior. See the denominators, audit findings, and evidence limits in the [results](evaluation/RESULTS.md).

## Current implementation and planned work

| Status | Scope |
| --- | --- |
| Implemented in the historical prototypes | Local inference, two prompted roles, persistence, audit and validation, and diagnostics |
| Implemented in the desktop reference build | Python/PySide6 transparent overlay, six task states, shared result inspection from either avatar, and native Windows window-order handling |
| Reported on Windows | Startup and visible mock completion in the earlier build, followed by the editor window-order fix in the December handoff |
| Measured on Linux | Short avatar-only resource measurements and display-scale tests documented in the November desktop report |
| Planned | A live model response through the redesigned overlay, broader Windows validation, and matched-budget comparisons on held-out tasks |

The historical experiments use synthetic tasks and small audit samples. The model comparison lacks independent reproduction and human peer review. Windows resource use and compatibility across devices and display configurations remain open. Kimi is a candidate for a future model comparison, subject to access and terms.

This repository contains public research documentation and a neutral avatar demo. The project used AI-assisted development and report preparation. See the [roadmap](ROADMAP.md) for the proposed evaluation order.
