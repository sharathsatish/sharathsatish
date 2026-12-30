# AI Assets Repository — Build Plan

> Spec-driven development toolkit for professional-grade coding across the full SDLC.
> Target: solo devs AND small teams (progressive complexity). Language-agnostic core with stack overlays.

---

## Philosophy

- **Spec before code** — never implement without an approved spec
- **Outcomes over output** — measure against acceptance criteria, not lines shipped
- **Minimum viable spec** — smallest spec that prevents the wrong implementation
- **Evals always** — you can't improve what you don't measure; every asset type has evals
- **Human-in-the-loop gates** — AI accelerates, humans decide at phase transitions

---

## The Two Dimensions

Every asset in this repo lives at the intersection of two dimensions:

**Dimension 1: SDLC Phase** (when you use the asset)
```
Discovery → Specification → Design → Implementation → Testing → Review → Deployment → Operations
```

**Dimension 2: AI Asset Type** (what kind of asset it is)
```
Thinking Patterns → Prompts → Skills → Chain Skills → Agents → Orchestrators
                                    ↑ all validated by Evals
                                    ↑ all prioritized by Prioritization frameworks
```

---

## Repository Structure

```
ai-assets/
│
├── README.md                          # Front door: navigation, quick-start, philosophy
├── CLAUDE.md                          # Master Claude Code config (copy to any project)
│
├── .claude/
│   ├── settings.json                  # Recommended permissions + hooks
│   └── commands/                      # Custom slash commands
│       ├── prd.md                     # /prd — generate PRD from feature idea
│       ├── tech-spec.md               # /tech-spec — generate tech spec from PRD
│       ├── adr.md                     # /adr — Architecture Decision Record
│       ├── test-plan.md               # /test-plan — generate test plan from spec
│       ├── code-review.md             # /code-review — structured review checklist
│       ├── spec-check.md              # /spec-check — validate spec against 6 quality questions
│       ├── skill-check.md             # /skill-check — evaluate a skill definition
│       ├── agent-check.md             # /agent-check — evaluate an agent design
│       ├── eval-run.md                # /eval-run — run evals on any AI asset
│       └── prioritize.md              # /prioritize — RICE/effort-impact scoring
│
├── thinking/                          # LAYER 1: Structured reasoning frameworks
│   ├── README.md
│   ├── patterns/
│   │   ├── chain-of-thought.md        # Step-by-step explicit reasoning
│   │   ├── tree-of-thought.md         # Branch-explore-evaluate; best for design choices
│   │   ├── first-principles.md        # Decompose to fundamentals before building up
│   │   ├── red-team.md                # Adversarial self-challenge; use after any design
│   │   ├── pros-cons-matrix.md        # Weighted trade-off evaluation
│   │   ├── five-whys.md               # Root cause analysis for bugs and product problems
│   │   ├── rubber-duck.md             # Explain-to-understand; surfaces hidden assumptions
│   │   └── pre-mortem.md              # Imagine failure, work backwards; use before launch
│   └── evals/
│       └── thinking-quality-rubric.md # How to score reasoning quality (5 dimensions, 1-5 scale)
│
├── prompts/                           # LAYER 2: Atomic, single-turn prompt templates
│   ├── README.md
│   ├── 01-discovery/
│   │   ├── problem-framing.md         # Extract real problem from vague request
│   │   ├── requirements-extraction.md # Structure requirements from stakeholder input
│   │   └── stakeholder-alignment.md   # Surface conflicting goals early
│   ├── 02-design/
│   │   ├── architecture.md            # Evaluate design options; force trade-off reasoning
│   │   ├── api-design.md              # API-first design (REST / GraphQL / events)
│   │   └── data-model.md              # Data modeling with constraints + access patterns
│   ├── 03-implementation/
│   │   ├── task-breakdown.md          # Decompose spec into atomic implementation tasks
│   │   ├── code-generation.md         # Code gen grounded in spec (not vibes)
│   │   ├── debugging.md               # Systematic debugging workflow
│   │   └── refactoring.md             # Safe refactoring with test coverage guidance
│   ├── 04-testing/
│   │   ├── test-generation.md         # Generate unit/integration tests from spec
│   │   └── edge-cases.md              # Systematically surface edge cases
│   ├── 05-review/
│   │   ├── code-review.md             # Correctness, security, maintainability
│   │   └── security-review.md         # OWASP-aligned security review
│   ├── 06-deployment/
│   │   ├── release-notes.md           # Generate release notes from commits + spec
│   │   └── deployment-checklist.md    # Pre-deployment verification prompt
│   └── evals/
│       └── prompt-quality-rubric.md   # Clarity, specificity, output format, grounding
│
├── skills/                            # LAYER 3: Named, versioned, evaled AI capabilities
│   ├── README.md                      # Skill vs prompt vs agent; skill lifecycle
│   ├── templates/
│   │   └── skill-template.md          # Standard skill schema (YAML front-matter + sections)
│   ├── catalog/
│   │   ├── extract-requirements.md    # Parse + structure requirements from raw input
│   │   ├── generate-acceptance-criteria.md  # Given/When/Then from user stories
│   │   ├── identify-edge-cases.md     # Surface edge cases from spec
│   │   ├── score-complexity.md        # Fibonacci story point estimation with reasoning
│   │   ├── generate-test-cases.md     # Test cases from spec + code
│   │   ├── summarize-diff.md          # Explain code diff in plain English
│   │   ├── flag-security-risks.md     # OWASP-aligned security flags
│   │   ├── generate-adr.md            # Generate ADR from decision context
│   │   ├── draft-prd.md               # Draft PRD from problem statement
│   │   └── prioritize-backlog.md      # Apply RICE scoring to feature list
│   └── evals/
│       ├── skill-eval-template.md     # How to write evals for any skill
│       └── skill-quality-rubric.md    # Score the skill definition itself (not its output)
│
├── chains/                            # LAYER 4: Skills composed in sequence or parallel
│   ├── README.md                      # What chains are; composition patterns; when to chain
│   ├── templates/
│   │   └── chain-template.md          # Standard chain schema: steps, inputs, outputs, error handling
│   ├── catalog/
│   │   ├── problem-to-prd.md          # problem-framing → requirements-extraction → draft-prd
│   │   ├── prd-to-tech-spec.md        # draft-prd → architecture → tech-spec template
│   │   ├── spec-to-tasks.md           # tech-spec → score-complexity → task-breakdown
│   │   ├── code-to-review.md          # summarize-diff → flag-security-risks → code-review
│   │   └── feature-to-release.md      # spec → implementation tasks → tests → release notes
│   └── evals/
│       ├── chain-eval-template.md     # How to eval multi-step chains
│       └── chain-quality-rubric.md    # Scoring: accuracy, error propagation, coherence
│
├── agents/                            # LAYER 5: Goal-directed systems with memory + tools
│   ├── README.md                      # Agent design principles; agent vs chain; failure modes
│   ├── templates/
│   │   └── agent-template.md          # Standard agent schema: goal, tools, memory, evals
│   ├── catalog/
│   │   ├── spec-writer-agent.md       # Owns spec lifecycle: problem → approved spec
│   │   ├── code-reviewer-agent.md     # Continuous review with memory of codebase patterns
│   │   ├── test-engineer-agent.md     # Generates + maintains test suite from specs
│   │   ├── release-manager-agent.md   # Owns release checklist + release notes
│   │   ├── prioritization-agent.md    # Maintains + scores product backlog continuously
│   │   └── onboarding-agent.md        # Helps new devs understand a codebase
│   └── evals/
│       ├── agent-eval-template.md     # How to eval agents (task completion, tool use, safety)
│       └── agent-quality-rubric.md    # Scoring: goal achievement, efficiency, safety
│
├── orchestrators/                     # LAYER 6: Multi-agent coordination systems
│   ├── README.md                      # Orchestration patterns; when to orchestrate vs chain
│   ├── templates/
│   │   └── orchestrator-template.md   # Standard orchestrator schema
│   ├── patterns/
│   │   ├── sequential.md              # Agent A → B → C linear pipeline
│   │   ├── parallel.md                # Agents A+B simultaneously, results merged
│   │   ├── conditional.md             # Route to different agents based on state
│   │   ├── supervisor.md              # One agent reviews/approves another's output
│   │   └── debate.md                  # Two agents argue opposing positions; supervisor decides
│   ├── catalog/
│   │   ├── sdlc-orchestrator.md       # Full SDLC: discovery → release, multi-agent
│   │   ├── review-orchestrator.md     # Parallel: code + security + perf review agents
│   │   └── spec-validation-orchestrator.md  # spec-writer → red-team → approver
│   └── evals/
│       ├── orchestrator-eval-template.md
│       └── orchestrator-quality-rubric.md
│
├── evals/                             # LAYER 7: Cross-cutting evaluation framework
│   ├── README.md                      # Eval philosophy: what, why, how often, how to automate
│   ├── framework/
│   │   ├── eval-design-guide.md       # How to design a good eval for any AI asset
│   │   ├── golden-dataset-guide.md    # Building + maintaining ground truth datasets
│   │   ├── scoring-guide.md           # Numeric vs categorical; inter-rater agreement
│   │   └── regression-testing-guide.md # Evals in CI/CD; tracking score over time
│   ├── templates/
│   │   ├── eval-case-template.md      # Single eval case: input → expected output → scoring fn
│   │   ├── eval-suite-template.md     # Collection of eval cases for one asset
│   │   └── human-eval-form.md         # Template for human labeler eval forms
│   └── examples/
│       ├── prd-eval-suite.md          # Example eval suite for the draft-prd skill
│       └── code-review-eval-suite.md  # Example eval suite for the code-review skill
│
├── prioritization/                    # LAYER 8: Frameworks for deciding what to build
│   ├── README.md                      # Why prioritization is an AI-augmentable skill
│   ├── frameworks/
│   │   ├── rice-scoring.md            # Reach × Impact × Confidence ÷ Effort
│   │   ├── effort-impact-matrix.md    # 2×2: quick wins / big bets / fill-ins / time sinks
│   │   ├── kano-model.md              # Basic / Performance / Excitement feature categories
│   │   ├── cost-of-delay.md           # Time-value of features; CD3 scoring
│   │   └── opportunity-scoring.md     # Jobs-to-be-done based prioritization
│   └── prompts/
│       ├── backlog-scoring.md         # Apply RICE to a feature list
│       ├── trade-off-analysis.md      # Compare two competing priorities
│       └── now-next-later.md          # Sort backlog into time horizons
│
├── specs/                             # SDLC spec templates + worked examples
│   ├── templates/
│   │   ├── 01-problem-statement.md    # WHO / WHAT / WHY before any design
│   │   ├── 02-prd.md                  # User stories, acceptance criteria, non-goals, metrics
│   │   ├── 03-tech-spec.md            # Design, dependencies, risks, rollout plan
│   │   ├── 04-adr.md                  # Architecture Decision Record
│   │   ├── 05-test-plan.md            # Test strategy, cases, edge cases, acceptance gates
│   │   ├── 06-deployment-runbook.md   # Step-by-step deployment + rollback plan
│   │   └── 07-postmortem.md           # Incident / failure retrospective template
│   └── examples/
│       └── user-auth/                 # Worked example: complete spec chain for user auth feature
│           ├── 01-problem-statement.md
│           └── 02-prd.md
│
├── workflows/                         # End-to-end SDLC narrative guides
│   ├── 00-overview.md                 # Full SDLC map: phases, assets, human gates, time estimates
│   ├── 01-discovery-to-spec.md        # Problem → approved spec (which assets to use, in order)
│   ├── 02-spec-to-implementation.md   # Spec → working code (chains, agents, checkpoints)
│   └── 03-implementation-to-release.md # Code → deployed + monitored
│
├── overlays/                          # Stack-specific CLAUDE.md overrides
│   ├── python-fastapi/
│   │   └── CLAUDE.md                  # Python conventions, FastAPI patterns, testing with pytest
│   └── typescript-react/
│       └── CLAUDE.md                  # TS conventions, React patterns, testing with Vitest
│
└── checklists/                        # Human-in-the-loop gate documents
    ├── definition-of-ready.md         # Is the spec complete enough to implement?
    ├── definition-of-done.md          # Is the implementation complete enough to ship?
    └── pre-launch.md                  # Final pre-deployment human gate
```

---

## Asset Type Hierarchy

```
Thinking Patterns          How to reason
       ↓ inform
Prompts                    What to ask (single-turn, ad-hoc)
       ↓ packaged into
Skills                     Named, versioned, evaled capabilities (atomic)
       ↓ composed into
Chain Skills               Sequential / parallel skill pipelines
       ↓ given memory + tools →
Agents                     Goal-directed systems (persistent, stateful)
       ↓ coordinated by
Orchestrators              Multi-agent systems (complex workflows)
       ↑ all validated by
Evals                      Quality assurance for every layer
       ↑ decisions guided by
Prioritization             What to build, in what order
```

---

## SDLC Phase → Asset Map

| Phase | Goal | Key Assets | Human Gate |
|-------|------|------------|------------|
| Discovery | Understand the real problem | `thinking/patterns/five-whys`, `prompts/01-discovery/`, `skills/extract-requirements` | Problem statement sign-off |
| Specification | Capture what to build and why | `specs/templates/01-03`, `chains/problem-to-prd`, `agents/spec-writer-agent` | PRD + Tech Spec approval |
| Design | Decide how to build it | `thinking/patterns/tree-of-thought`, `prompts/02-design/`, `specs/templates/04-adr` | Architecture review |
| Implementation | Build it right | `prompts/03-implementation/`, `chains/spec-to-tasks`, `.claude/commands/tech-spec` | Code review |
| Testing | Verify it works | `skills/generate-test-cases`, `specs/templates/05-test-plan`, `agents/test-engineer-agent` | Test plan sign-off |
| Review | Catch what's wrong | `chains/code-to-review`, `agents/code-reviewer-agent`, `prompts/05-review/` | Review approval |
| Deployment | Ship safely | `specs/templates/06-deployment-runbook`, `checklists/pre-launch` | Deploy approval |
| Operations | Keep it running | `specs/templates/07-postmortem`, `prompts/06-deployment/` | Incident review |

---

## Skill Schema (Standard Format)

Every skill in `skills/catalog/` follows this structure:

```markdown
---
name: skill-name
version: 1.0.0
description: One sentence — what this skill does
category: discovery | design | implementation | testing | review | deployment
inputs:
  - name: field_name
    type: string | list | object
    description: what this field contains
    required: true | false
output:
  type: string | object | list
  description: what the skill produces
  format: markdown | json | yaml | plain
thinking_pattern: chain-of-thought | tree-of-thought | first-principles | red-team | none
human_review_required: true | false
---

## System Prompt
[Instruction given to the AI — defines behavior, constraints, output format]

## User Prompt Template
[Template with {{input_field}} placeholders]

## Examples
### Example 1
**Input:** ...
**Output:** ...

## Known Limitations
[What this skill doesn't handle well]

## Eval Suite
[2-3 eval cases inline, or link to evals/]
```

---

## Chain Schema (Standard Format)

Every chain in `chains/catalog/` follows this structure:

```markdown
---
name: chain-name
version: 1.0.0
description: What this chain produces end-to-end
steps:
  - step: 1
    skill: extract-requirements
    input_from: user_input
    output_to: structured_requirements
  - step: 2
    skill: draft-prd
    input_from: structured_requirements
    output_to: prd_draft
error_handling: stop_on_failure | continue_with_flag | retry_once
human_checkpoints:
  - after_step: 2
    check: PRD review before proceeding
---

## Purpose
## Step-by-Step Walkthrough
## Example Run (with sample inputs/outputs at each step)
## Error Handling
## Eval Suite
```

---

## Agent Schema (Standard Format)

Every agent in `agents/catalog/` follows this structure:

```markdown
---
name: agent-name
version: 1.0.0
description: Goal this agent is designed to achieve
goal: [One sentence goal statement]
tools:
  - tool: read_file
  - tool: write_file
  - tool: run_skill
memory:
  type: none | session | persistent
  what_to_remember: [description]
triggers:
  - trigger: [what initiates this agent]
termination:
  - condition: [when the agent stops]
human_checkpoints:
  - checkpoint: [when human review is required]
failure_modes:
  - mode: [known failure] → mitigation: [how to handle]
---

## Goal
## Behavior Description
## Tool Usage
## Memory Strategy
## Example Session
## Failure Modes + Mitigations
## Eval Suite
```

---

## Orchestrator Pattern Reference

| Pattern | When to Use | Human Gate |
|---------|-------------|------------|
| Sequential | Each step depends on previous; linear pipeline | At each phase transition |
| Parallel | Independent sub-tasks; merge at end | After merge/consolidation |
| Conditional | Different agents for different input types | At routing decision |
| Supervisor | High-stakes output; one agent validates another | After validation |
| Debate | Controversial decisions; want adversarial pressure testing | After debate summary |

---

## Eval Framework Summary

Every asset type has evals. The eval framework provides:

1. **Eval Case Template** — `input + expected_output_shape + pass_criteria + score_weight`
2. **Eval Suite** — collection of cases for one asset; defines pass threshold
3. **Scoring Guide** — how to score 0.0–1.0; what partial credit looks like
4. **Human Eval Form** — when AI scoring isn't enough; structured human judgment form
5. **Regression Guide** — how to run evals on change; track score over time

Use with **autotune** to run mutation loops: eval → score → mutate → eval → accept/reject.

---

## Prioritization Framework Quick Reference

| Framework | Best for | AI Assist Level |
|-----------|----------|-----------------|
| RICE Scoring | Quarterly roadmap decisions | High — AI can estimate Reach/Impact |
| Effort-Impact Matrix | Sprint planning | Medium — AI estimates effort |
| Kano Model | Feature categorization | High — AI classifies from user stories |
| Cost of Delay | Sequencing decisions | Medium — AI reasons about time-value |
| Opportunity Scoring | JTBD-aligned roadmaps | High — AI maps features to jobs |

---

## Quick-Start Paths

### "I'm a solo dev starting a new feature"
1. `specs/templates/01-problem-statement.md` — fill this out first
2. Run `/prd` — generate the PRD
3. Run `/tech-spec` — generate the tech spec
4. Run `/spec-check` — validate the spec
5. Get human sign-off (even if you are the human)
6. `chains/spec-to-tasks.md` — break into tasks
7. Build. Test against acceptance criteria.

### "I'm a PM writing a spec"
1. `thinking/patterns/five-whys.md` — understand the root problem
2. `prompts/01-discovery/problem-framing.md` — frame it clearly
3. `chains/problem-to-prd.md` — run the chain
4. `specs/templates/02-prd.md` — fill or refine the output
5. `/spec-check` — validate before handing to engineering

### "I'm setting up AI tooling for my team"
1. Copy `CLAUDE.md` to your project root
2. Copy `.claude/` to your project root
3. Copy the relevant `overlays/` CLAUDE.md for your stack
4. Pick 2-3 agents from `agents/catalog/` to start with
5. Set up evals for those agents using `evals/templates/`
6. Run `/eval-run` on a sample to baseline quality

---

## Connection to Existing Repos

| Repo | Role in this ecosystem |
|------|------------------------|
| **ai-assets** (this repo) | The library — templates, skills, agents, evals, frameworks |
| **autotune** | The improver — uses evals from this repo to run mutation loops and improve assets |
| **spec-kit-fleet** | The orchestrator — runs multi-agent SDLC workflows using agents from this repo |
| **prompt-craft** | The prompt library — prompts here are a curated subset; prompt-craft has more |

---

## Build Order (when implementing)

Recommended implementation sequence for highest value/effort ratio:

1. `CLAUDE.md` + `.claude/commands/` — immediate usability in Claude Code
2. `specs/templates/` — core spec artifacts (01-03 first)
3. `thinking/patterns/` — referenced by all other layers
4. `skills/templates/` + 3 core skills (extract-requirements, draft-prd, generate-test-cases)
5. `evals/framework/` — eval infrastructure before building more assets
6. `chains/catalog/` — compose the skills built in step 4
7. `agents/catalog/` — 2-3 highest-value agents
8. `orchestrators/` — after agents are stable
9. Full skill catalog, prompts, workflows, prioritization, overlays
10. `specs/examples/user-auth/` — worked example for docs/onboarding

---

*This plan was generated on 2026-05-25. Start with the build order above. Use autotune to improve assets after initial implementation.*
