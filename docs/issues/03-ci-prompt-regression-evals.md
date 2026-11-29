# feat(ci): Add automated prompt regression and evaluation gates (Promptfoo / OPF Evals)

## Context & Motivation
Prompts are code. When prompt templates are edited during refactoring or feature development, subtle wording changes can lead to regressions:
* Model hallucination or safety filter triggers.
* Broken structured outputs (JSON schema mismatch).
* Regression in classification accuracy or tone.

Without automated evaluation in CI, prompt changes risk breaking production workflows silently.

## Goals & Requirements
1. **Automated Evaluation Pipeline:**
   * Integrate evaluation runners (Promptfoo / built-in OPF evals) into GitHub Actions (`stovo-toolchain` and OPF workflows).
   * Automatically detect modified `*.prompt.md` files or test cases in `evals/`.
2. **Quality Gates & Assertions:**
   * Run assertion checks: output schema validation, deterministic keyword checks, and LLM-assisted grading when configured.
   * Provide offline mock eval modes for CI runners that do not have external API keys.
3. **Reporting & Step Summary:**
   * Output visual diffs and evaluation score comparisons in GitHub Step Summary (`$GITHUB_STEP_SUMMARY`).
   * Fail the PR gate if prompt regression thresholds are violated.
