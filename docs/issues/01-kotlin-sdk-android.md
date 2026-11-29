# feat(sdk): Add lightweight Kotlin/Java loader and parser for Android

## Context & Motivation
Currently, Open Prompt Format provides SDK packages for Python (`packages/python`), Go (`packages/go`), and Rust (`packages/rust`). 

However, within the Stovo ecosystem, mobile applications such as `stovo-android` require local prompt loading, parameter binding, and role-based message extraction directly on Android devices without relying on external runtimes or heavy Python dependencies.

Adding a native Kotlin/Java loader enables mobile clients to use identical versioned prompt templates (`*.prompt.md`, `opf.yaml`) with type safety and zero network latency.

## Goals & Requirements
1. **Lightweight Kotlin Loader Module:**
   * Create `packages/kotlin` or an Android-compatible Gradle library module.
   * Minimal third-party dependencies (compatible with standard Android minSdk and JVM target).
2. **Format & Spec Compatibility:**
   * Parse frontmatter YAML metadata (`opf/0.2` and experimental `opf/0.3`).
   * Extract chat sections (`## system`, `## user`, `## assistant`, custom role headers).
   * Perform mustache-style variable substitution (e.g., `{{ input_var }}`) with type checking against declared inputs.
3. **Structured Output:**
   * Output structured messages: `List<PromptMessage>` with `role` and `content` ready for LLM client SDKs.
4. **Testing & Parity:**
   * Unit tests verifying parity against standard fixtures in `fixtures/` and compliance with `spec/SYNTAX.md`.
