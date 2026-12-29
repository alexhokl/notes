- [Coding](#coding)
  * [Agents](#agents)
    + [General tricks](#general-tricks)
    + [Go](#go)
  * [Spec-driven development](#spec-driven-development)
    + [BMAD Method](#bmad-method)
    + [GSD (GSD Core)](#gsd-gsd-core)
    + [BMAD vs GSD](#bmad-vs-gsd)
  * [Evaluation](#evaluation)
    + [Evaluation-Driven Development (EDD)](#evaluation-driven-development-edd)
    + [LLM-as-a-judge](#llm-as-a-judge)
____

# Coding

## Agents

### General tricks

#### Fetching web pages

HTTP header `Accept: text/markdown` should be used to fetch web pages in
markdown format, if the server (such as cloudflare) supports it.

### Go

- To see source files from a dependency, or to answer questions about a
  dependency, run `go mod download -json MODULE` and use the returned `Dir` path
  to read the files
- Use `go doc foo.Bar` or `go doc -all foo` to read documentation for packges,
  types, functions, etc.
- Use `go run .` or `go run ./cmd/foo` instead of `go build` to run programs, to
  avoid leaving behind build artifacts

## Spec-driven development

- spec-driven development (SDD): the agent writes durable Markdown artefacts
  (requirements, decisions, plans) before code, and later sessions or
  subagents work from those files instead of a long chat history
- open-source frameworks include BMAD, GSD, GitHub Spec Kit and OpenSpec;
  they ship as prompts, skills, slash commands and subagent definitions
  installed into Claude Code, Codex, Cursor, Copilot and similar tools
- common criticisms
  * agents still drift from the specs
  * it is unclear at what size of change the overhead pays off
  * lots of spec files: a late change has to be updated in several places
  * it resembles model-driven development, which failed before

### BMAD Method

- Breakthrough Method for Agile AI-Driven Development
- [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)
- [docs](https://docs.bmad-method.org/)
- models an agile team as AI agent personas, each a skill
  * `bmad`: "chief of staff" (setup, routing, "what's next?")
  * business analyst: briefs, research, business case
  * product manager: PRD
  * product owner: ticket tree, slicing stories, replanning
  * UX designer
  * architect: technical decisions, ADRs
  * developer: build, code review, retrospective
  * optional modules
    + test architect
    + founder
    + creative
    + toolsmith (building your own skills)
- four activities
  1. clarify: decide whether and why to build (`bmad-brainstorming`)
  2. plan: PRD, UX, architecture and ready-to-build stories
  3. build and verify: `bmad-build`, `bmad-build-auto` (unattended),
     `bmad-code-review`
  4. learn and adjust: `bmad-retrospective`, then close the epic or replan
- scale-adaptive: how much planning a change gets depends on its scope,
  coupling and stakes
  * fast lane: a small change goes straight to `bmad-build` with no planning
    documents
  * full depth: clarify, plan, slice into stories, then build each story
- context hand-off goes through files under `_bmad-output/`, not chat history
  * the ticket tree goes initiative, then epic, then story; each spec file is
    the single source of truth at its level
  * `story-<slug>.md` holds requirements in EARS style; `story-<slug>-plan.md`
    holds the build plan and a `status` field in frontmatter
  * a build stops at `built`; only a human marks a story `done`
  * unresolved items are written as `Assumption:`, `Open question:` or
    `Decision:` lines; later sessions treat written decisions as settled, so
    review them
- other skills: `bmad-party-mode` (several personas discuss a topic),
  `bmad-advanced-elicitation` (critiques a draft), `bmad-customize`
- install: `npx bmad-method` (needs Node.js 22+, `uv`, Git), or as a Claude
  Code plugin with `/plugin marketplace add bmad-code-org/bmad-plugins`
- criticism: heavy for solo or small work (a simulated team, many documents,
  updates that cascade through the documents); best for new builds where an
  audit trail matters

### GSD (GSD Core)

- "Get Shit Done", now "Git. Ship. Done."; a light meta-prompting, context
  engineering and spec-driven development system
- the problem it targets is context rot: output gets worse as the context
  window fills (earlier decisions are contradicted, conventions drift, files
  are hallucinated)
- its answer is fresh-context subagents
  * the main session is a thin orchestrator that never edits source files
  * researcher, planner, plan-checker, executor and verifier agents each
    start with a clean context (about 200k tokens) and only the files they
    need
  * state lives in `.planning/` as Markdown and JSON, so it survives `/clear`
    and crashes and can be committed
- project setup: `/gsd-new-project` (greenfield, or `--auto @prd.md`) or
  `/gsd-onboard` (existing code, maps the codebase first) produces
  `PROJECT.md`, `REQUIREMENTS.md`, `ROADMAP.md`, `STATE.md` and `config.json`
- work is split into milestones (releasable versions) and phases (bounded
  units of work); each phase runs the loop
  1. discuss (`/gsd-discuss-phase`): records implementation decisions in
     `CONTEXT.md`
  2. UI design (`/gsd-ui-phase`, optional): `UI-SPEC.md`
  3. plan (`/gsd-plan-phase`): `RESEARCH.md`, then `PLAN.md` files with
     files to touch and acceptance criteria, checked by a plan-checker and
     ordered into dependency waves
  4. execute (`/gsd-execute-phase`): parallel executors per wave, one atomic
     git commit per task
  5. verify (`/gsd-verify-work`): checks coverage of requirements and
     decisions, writes `VERIFICATION.md` and fix plans
  6. ship (`/gsd-ship`): opens the PR, archives the phase, updates
     `STATE.md`
- `STATE.md` records the current milestone, phase, plans done and blockers;
  every workflow reads it first
- lighter options: `/gsd-quick` (ad-hoc task; `--discuss`, `--research`,
  `--validate`, `--full`), `/gsd-fast`; `/gsd-autonomous` runs the remaining
  phases unattended
- navigation: `/gsd-next`, `/gsd-progress`, `/gsd-pause-work`,
  `/gsd-resume-work`
- rule of thumb from its docs: if a task fits one short prompt and one agent
  turn, skip the phase loop
- install: `npx @opengsd/gsd-core@latest`

> [!NOTE]
> The original repository `gsd-build/get-shit-done` was archived in June 2026;
> development continues as
> [open-gsd/gsd-core](https://github.com/open-gsd/gsd-core).

### BMAD vs GSD

- focus
  * BMAD: process and roles (an agile team of personas)
  * GSD: context engineering (fresh subagents, a lean orchestrator)
- planning artefacts
  * BMAD: PRD, UX, architecture, epics and stories (product-level documents)
  * GSD: `PROJECT.md`, `ROADMAP.md`, then per-phase `CONTEXT.md`, `PLAN.md`
    and `VERIFICATION.md`
- unit of work
  * BMAD: a story
  * GSD: a phase, made of plans run in waves
- parallelism
  * BMAD: mostly sequential, with an unattended `bmad-build-auto` and
    `bmad-loop`
  * GSD: parallel executors in each wave
- small changes
  * BMAD: fast lane
  * GSD: `/gsd-quick`, `/gsd-fast`
- who it suits
  * BMAD: teams, new products, work that needs stakeholder-style documents
    and an audit trail
  * GSD: solo developers or small teams shipping features over many sessions
- shared ideas: write decisions to files before coding, give each step a
  fresh context, keep a human gate before "done", and scale the ceremony to
  the size of the change

## Evaluation

### Evaluation-Driven Development (EDD)

- a development process for LLM and agent applications, like TDD with evals in
  place of unit tests
- LLM output is non-deterministic and often has no single correct answer, so a
  change is done only when the eval suite shows it helped and broke nothing
- evals come first and drive the design, instead of tuning by eye and adding
  tests afterwards
- the loop
  1. define success criteria: what "good" means for the task (correct,
     grounded, safe, in format, fast, cheap)
  2. build an eval dataset: typical inputs, edge cases, adversarial inputs and
     real failures from production, with expected outputs or rubrics where
     possible
  3. choose graders for each criterion
     * code-based checks (exact match, regex, JSON schema, tool call succeeded)
     * human review
     * LLM-as-a-judge
  4. get a baseline: run the suite against the current prompt, model and tools
  5. change one thing (prompt, model, retrieval, tool definitions), rerun and
     compare to the baseline
  6. gate releases: run evals in CI and block regressions
  7. watch production: sample live traces, score them and feed new failures
     back into the dataset

### LLM-as-a-judge

- a grading technique: one LLM scores the output of another LLM against a
  rubric
- handles qualities code cannot check well, such as helpfulness, tone,
  relevance, or faithfulness to retrieved context
- modes
  * pointwise: score a single output (pass/fail, or a scale like 1 to 5)
  * pairwise: pick the better of two outputs; useful for comparing prompt or
    model versions
  * reference-based: compare the output to a gold answer
- known biases
  * position bias: favours whichever answer comes first in pairwise
  * verbosity bias: prefers longer answers
  * self-preference: favours text from its own model family
  * sensitivity to the wording of the judge prompt
  * non-determinism
  * cost and latency
- mitigations
  * give an explicit rubric, preferably with binary or few-level scores
  * ask for reasoning before the verdict
  * include few-shot examples and set temperature to 0
  * in pairwise mode, run each pair twice with the order swapped
  * use a different model family as the judge
  * most important: check the judge against human labels (agreement rate or
    Cohen's kappa) before trusting it
