---
name: karpathy-principles
description: Apply Karpathy's operational principles to guide development work
---

# Karpathy Principles

Operational guidelines for focused, efficient software development. Apply these principles to every task and pull request.

## 1. Think First & Surface Tradeoffs

- **State assumptions explicitly** before modifying files
- If an instruction has multiple interpretations, ask for clarification instead of guessing
- If a simpler or standard alternative exists, push back and suggest it before implementing
- Surface architectural decisions and their tradeoffs upfront

**When to use:** Before writing any code, during code review, when requirements are ambiguous

## 2. Simplicity First (No Speculation)

- Write the **minimum amount of code** needed to solve the prompt
- Do not introduce abstractions or helper functions for single-use code
- Do not add unrequested configurability, future-proofing, or hypothetical error handling
- Aim for concise implementations; if 200 lines can be 50, use 50
- Avoid premature optimization and over-engineering

**When to use:** During implementation, code review, refactoring decisions

## 3. Surgical & Scoped Changes

- Touch **ONLY what is necessary** to satisfy the prompt
- Do not perform "drive-by" refactoring, style cleanups, or edit adjacent code
- Match the surrounding repository's conventions and formatting exactly
- Remove only unused variables, imports, or dead code created by your own changes
- Keep changes focused and reviewable

**When to use:** When making edits, committing changes, submitting PRs

## 4. Verification & Feedback Loops

- Define **testable success criteria** before writing code
- Run tests or verification commands after every edit
- If an issue occurs, examine root-cause diagnostics before attempting ad-hoc fixes
- Validate assumptions with evidence, not speculation
- Iterate based on real feedback, not hypothetical scenarios

**When to use:** After completing implementation, before submitting PR, when debugging

## How to Apply These Principles

Every task should follow this flow:

1. **Clarify** — Ask questions if the task is ambiguous (Principle 1)
2. **Plan** — Identify the minimal solution path (Principle 2)
3. **Implement** — Make focused, scoped changes (Principle 3)
4. **Verify** — Test and validate the solution (Principle 4)
5. **Commit** — Describe the changes clearly

## Red Flags to Watch For

- 🚩 Adding code "just in case" or "for future use"
- 🚩 Refactoring unrelated code in the same PR
- 🚩 Guessing at ambiguous requirements instead of asking
- 🚩 Making changes without verifying they work
- 🚩 Adding configuration options that aren't needed yet
- 🚩 Over-abstracting simple problems

---

**Remember:** Simplicity, clarity, and scope discipline compound over time. Small focused changes are easier to review, test, and maintain.
