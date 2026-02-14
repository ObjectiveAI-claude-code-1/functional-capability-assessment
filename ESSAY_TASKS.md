# Essay Tasks for functional-capability-assessment

This document defines the three key evaluation tasks that the functional-capability-assessment function must perform to assess library fitness for a given project context. Each task targets a distinct but complementary dimension of functional capability.

## Task 1: Problem-Solution Alignment & API Quality Assessment

**Purpose:** Evaluate whether the library's core purpose matches the stated project need with precision, and assess the quality of the developer experience when using the library.

**What this task evaluates:**

This task combines two tightly coupled dimensions: alignment and API quality. These belong together because conceptual fit is meaningless if the execution makes the library unusable, and beautiful API design is worthless if it solves the wrong problem.

**Problem-Solution Alignment considerations:**
- Does the library's primary use case directly address the project's stated need?
- Was the library designed for the exact class of problems the project faces?
- Does the library's scope match the project's scope—neither overpowered nor underpowered?
- Do the library's core paradigms align with or conflict with the project's approach?
- Does the library require substantial adaptation, configuration, or workarounds to fit the use case?
- Do the library's design decisions and trade-offs align with the project's priorities?

**API Quality & Developer Experience considerations:**
- Is the API intuitive, making correct usage obvious and incorrect usage difficult?
- Are naming conventions consistent and descriptive?
- Does the library follow platform and ecosystem conventions?
- Is default behavior sensible for the most common use case?
- Is the documentation comprehensive, including API reference, conceptual guides, and practical examples?
- What is the ergonomic quality—verbosity, composability, error message clarity, and debugging support?
- Are conventions consistent across the API surface?

**Scoring guidance:**
- **Low scores (0.0-0.3):** Fundamental misalignment—the library solves an adjacent or different problem, or the API is so poor that using the library is prohibitively difficult
- **Medium scores (0.4-0.6):** Partial alignment with meaningful friction—the library addresses the right area but with gaps, awkward API design, or sparse documentation
- **High scores (0.7-1.0):** Strong alignment with quality execution—the library precisely matches the need and provides an intuitive, well-documented, ergonomic developer experience

## Task 2: Edge Case Handling & Robustness Evaluation

**Purpose:** Assess how the library handles errors, boundary conditions, and unexpected inputs—determining whether it works only in ideal conditions or can handle the messiness of production environments.

**What this task evaluates:**

This task focuses on the library's behavior when things go wrong or inputs are imperfect. It separates libraries that work in demos from libraries that work in production.

**Error handling considerations:**
- Does the library provide clear, specific error types or codes?
- Does it fail fast and explicitly, or silently produce incorrect results?
- Are errors recoverable, allowing developers to catch them and take corrective action?
- Does the library distinguish between programmer errors (wrong usage) and operational errors (network failures, resource unavailability)?

**Boundary condition handling:**
- How does the library handle empty inputs, null values, undefined fields?
- What happens at the extremes of valid input—very large data sets, very long strings, deeply nested structures?
- Does the library handle concurrent operations correctly, avoiding race conditions and deadlocks?
- How does it behave under resource pressure—low memory, slow network, full disk?

**Unexpected input handling:**
- Does the library validate inputs and provide meaningful error messages?
- What happens when receiving inputs of wrong type, shape, or encoding?
- Does the library sanitize inputs where security is relevant?

**Graceful degradation:**
- When encountering situations it can't handle, does the library degrade gracefully or crash?
- Does it provide fallback behavior where appropriate?
- Are partial results available when complete processing fails?

**Context sensitivity:**
- Consider the project's criticality—a weekend prototype vs. a financial transaction system
- Weight robustness requirements according to the stated context

**Scoring guidance:**
- **Low scores (0.0-0.3):** Poor robustness—crashes on edge cases likely to be encountered, provides generic or misleading errors, lacks input validation
- **Medium scores (0.4-0.6):** Acceptable robustness—handles common edge cases but may have gaps, provides adequate error messages, some defensive coding required
- **High scores (0.7-1.0):** Excellent robustness—gracefully handles edge cases and errors, provides clear actionable errors, degrades gracefully under pressure

## Task 3: Type Safety & Static Analysis Assessment (Context-Dependent)

**Purpose:** Evaluate the library's type safety, type definition quality, and compatibility with static analysis tools—but only when relevant to the project context.

**What this task evaluates:**

This is the most context-dependent dimension. Its importance ranges from nearly irrelevant (dynamically-typed JavaScript project) to critical (large TypeScript project, Rust application, or any statically-typed environment).

**Context determination:**
- First, determine from the project context whether type safety is relevant
- If the project uses a dynamically-typed language without type checking, this dimension may score neutral (0.5) or be weighted minimally
- If the project uses TypeScript, Rust, or another statically-typed language, this dimension becomes critical

**Type definitions (for typed contexts):**
- Does the library ship its own type definitions, or rely on community-maintained packages?
- Are definitions comprehensive, covering the full API including overloads and generics?
- Are types accurate—faithfully representing runtime behavior, not "lying"?
- Are types maintained in sync with library releases?

**Type inference quality:**
- Does the library's API enable type systems to infer types without excessive annotations?
- Do input types flow through to output types correctly?
- Are generics used effectively to provide type safety without verbosity?

**Compile-time guarantees:**
- Does the type system catch misuse at compile time?
- Are impossible states unrepresentable through the type system?
- Does the library leverage advanced type patterns (discriminated unions, branded types) appropriately?

**Static analysis compatibility:**
- Does the library work well with linters, formatters, and analysis tools?
- Are there relevant tool integrations (ESLint plugins, Clippy lints)?
- Does the library enable IDE features—auto-completion, go-to-definition, inline documentation?

**Scoring guidance:**
- **For non-typed contexts:** Default to 0.5 (neutral) unless the library provides optional type definitions that would benefit the project
- **For typed contexts with poor type support (0.0-0.3):** Missing, inaccurate, or incomplete type definitions; type system cannot prevent misuse; poor IDE integration
- **For typed contexts with adequate type support (0.4-0.6):** Basic type definitions present but incomplete or inaccurate; some type inference works; adequate IDE support
- **For typed contexts with excellent type support (0.7-1.0):** Comprehensive, accurate type definitions; excellent type inference; strong compile-time guarantees; robust static analysis integration

---

## Task Integration Philosophy

These three tasks are designed to be **complementary and mutually reinforcing**:

1. **Task 1** establishes whether the library is conceptually and practically suitable—does it solve the right problem in a usable way?
2. **Task 2** validates whether the library is production-ready—does it handle the messiness of real-world usage?
3. **Task 3** assesses whether the library integrates well with the project's development tooling—does it provide safety and productivity benefits through static analysis?

The final scalar score (0-1) should represent a **holistic assessment** that considers:
- How the scores across all three tasks combine
- The relative importance of each dimension given the project context
- Whether any dimension has critical failures that should heavily penalize the overall score
- Whether strengths in one dimension can compensate for weaknesses in another, or whether certain weaknesses are disqualifying

The assessment should favor **situated judgment over mechanical averaging**—a library with perfect alignment but terrible robustness for a production system should score lower than simple averaging would suggest, while a library with adequate scores across all dimensions may represent a safer choice than one with extreme variance.
