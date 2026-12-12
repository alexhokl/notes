- [Coding](#coding)
  * [Agents](#agents)
    + [General tricks](#general-tricks)
    + [Go](#go)
  * [Evaluation](#evaluation)
    + [Evaluation-Driven Development (EDD)](#evaluation-driven-development-edd)
    + [LLM-as-a-judge](#llm-as-a-judge)
    + [EDD vs LLM-as-a-judge](#edd-vs-llm-as-a-judge)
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
