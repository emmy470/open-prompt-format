# spec: Finalize OPF v0.3 draft (Namespace Extensions and Strict Input Validation)

## Context & Motivation
The OPF v0.3 specification draft (`spec/SYNTAX-0.3.md`) introduces critical features:
* Namespaced extension records (`extensions.<namespace>.*`).
* Strict parameter typing and nested object schema definitions.
* Compatibility and migration reports.

To promote v0.3 from experimental draft to the recommended standard across all language loaders (Python, Go, Rust, Kotlin), the schema and edge-case behavior need final validation and backward compatibility guarantees.

## Goals & Requirements
1. **Stabilize Extension Record Schema:**
   * Validate and freeze `spec/frontmatter-0.3.schema.json`.
   * Standardize how tool definitions, provider overrides, and eval metadata reside in `extensions`.
2. **Strict Input Types:**
   * Support enum constraints, default values, and nullable types in `inputs`.
   * Ensure consistent behavior when optional inputs are omitted.
3. **Loader Implementation Parity:**
   * Update and test Python (`packages/python`), Go (`packages/go`), and Rust (`packages/rust`) loaders to pass full v0.3 test suite.
   * Verify complete backward compatibility: prompts with `format: opf/0.2` must continue to load identically.
4. **Documentation & Release:**
   * Update `README.md`, `PUBLISHING.md`, and migration documentation.
