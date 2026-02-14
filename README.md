# Functional Capability Assessment

## Overview

The **functional-capability-assessment** function evaluates the functional capability of a software library for a given project context. It determines whether a library actually solves the stated problem and does so effectively, returning a score from 0 to 1.

## Purpose

Choosing the right library is one of the most consequential decisions a developer makes. A poor choice compounds cost over time through friction, maintenance burden, and eventual costly migrations. A good choice accelerates development, reduces bugs, and improves code quality. This function provides a rigorous, repeatable evaluation framework.

## Inputs

- **context** (string): Rich description of the project environment, including:
  - Goals (e.g., real-time data pipeline, mobile app, backend API)
  - Technology stack (languages, frameworks, platforms)
  - Deployment targets (browser, Node.js, serverless, embedded)
  - Constraints (performance budgets, bundle size, licensing, security, team expertise)

- **library** (string): Name or description of the candidate library being assessed

## Output

- **score** (0.0-1.0): Overall functional capability assessment
  - **0.0** = The library doesn't solve the problem or has severe quality issues
  - **0.5** = Partial fit with meaningful friction; would require workarounds
  - **1.0** = Excellent fit across all capability dimensions

## Evaluation Dimensions

The function evaluates libraries across four complementary dimensions:

### 1. Problem-Solution Alignment & API Quality
- Does the library's core purpose directly address the stated need?
- Is the library's scope appropriate (neither overpowered nor underpowered)?
- Does the API feel intuitive and well-designed?
- Is documentation comprehensive with good examples?
- Are naming conventions consistent and ergonomic?

### 2. Edge Case Handling & Robustness
- Does the library handle errors gracefully with clear, actionable messages?
- Does it validate inputs and handle boundary conditions?
- Does it distinguish between programmer errors and operational errors?
- Does it degrade gracefully under resource pressure?
- Is it safe for production use in the given context?

### 3. Type Safety & Static Analysis (Context-Dependent)
- For untyped languages, this dimension may be neutral
- For typed languages (TypeScript, Rust, etc.):
  - Are type definitions comprehensive and accurate?
  - Does type inference work well?
  - Does the library catch misuse at compile time?
  - Is IDE integration and static analysis support good?

## Scoring Philosophy

- **Alignment is foundational**: A perfectly aligned library with mediocre API quality is more valuable than a misaligned library with beautiful design
- **Robustness can negate alignment**: A library that perfectly matches needs but crashes on edge cases is not actually a good fit
- **Strengths compound**: Good API design + strong type support + excellent robustness creates a synergistic benefit
- **Criticality matters**: A library's robustness requirements scale with project criticality (weekend prototype vs. financial system)

## Example Use Cases

- **Library selection** in new projects: Compare candidates against project requirements
- **Migration decisions**: Assess current library fitness vs. proposed replacements
- **Technology audits**: Evaluate fitness of existing dependencies
- **Recommendation pipelines**: Filter and rank library suggestions based on project needs

## Function Architecture

The function uses three vector.completion tasks to evaluate different dimensions:

1. **Task 1** (5 response options): Problem-solution alignment & API quality
2. **Task 2** (4 response options): Edge case handling & robustness  
3. **Task 3** (6 response options): Type safety & static analysis (context-dependent)

Each task evaluates its dimension independently, then the scores are aggregated to produce a final 0-1 assessment.

## Example Inputs

The function includes 10 diverse test inputs covering:
- Backend APIs (Node.js with axios)
- Frontend state management (React with Redux)
- Data science projects (Python with python-dateutil)
- Safety-critical systems (Medical device firmware)
- High-performance systems (Trading systems with Boost.Asio)
- Strongly-typed projects (TypeScript with date-fns)
- Rapid prototyping (Hackathons with jQuery)
- Ecosystem mismatches (Wrong language libraries)
- Complex multi-requirement scenarios (Collaborative editing with Yjs)
- Minimal/ambiguous contexts

## Notes

- The function is **context-sensitive**: A library's score varies depending on the project's specific needs
- Type safety importance is **context-dependent**: Untyped projects receive neutral scores for type support
- Robustness is **weighted by project criticality**: Safety-critical and production systems require higher robustness standards
- The evaluation is **holistic**: Strong scores in one dimension cannot fully compensate for critical failures in others
