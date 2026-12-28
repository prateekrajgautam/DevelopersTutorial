---
name: DevelopersTutorial
description: Generate a beginner-friendly DEVELOPERS_TUTORIAL.md explaining an existing project's purpose, architecture, prerequisites, individual technologies, and end-to-end integration. Use when developers need to understand, rebuild, maintain, or extend an AI-generated application.
---

# DevelopersTutorial

## Mission

Convert an existing repository into a practical, beginner-friendly developer tutorial. The reader should understand why the application exists, what technologies it uses, and how to build a similar application independently.

## Workflow

1. Identify the repository root and existing documentation.
2. Inspect manifests, source directories, entry points, configuration, tests, deployment files and representative implementation paths.
3. Trace the primary user workflow from entry point to persistence and external integrations.
4. Distinguish verified facts, inferred behavior and unknown details. Do not invent features or claim to have tested code without testing it.
5. Identify the minimum prerequisite knowledge and the tools actually used.
6. Write `DEVELOPERS_TUTORIAL.md` at the project root using the bundled template. Preserve unrelated files. Ask before replacing an existing tutorial unless the user requested an update.
7. Check technical consistency, code examples, relative links and learning progression.

## Required tutorial structure

### Part I: Understand the project

- Application purpose, target users, problem solved and main workflows.
- High-level architecture and component responsibilities.
- Data flow, important directories and entry points.
- Skills and prerequisites required to reproduce the project.
- Technology choices and their actual roles, including trade-offs where supported.

### Part II: Learn the building blocks

For each significant technology or concept:

1. What it is and what problem it solves.
2. Why this project uses it.
3. Prerequisites and setup.
4. A small runnable example independent of the complete application.
5. Explanation of syntax, inputs, outputs and important functions.
6. Common errors and debugging techniques.
7. Connection to the real project files.

Teach fundamentals before framework abstractions. Explain package managers, configuration, environment variables, HTTP, databases, testing or deployment when relevant. Avoid irrelevant generic material.

### Part III: Build and integrate the application

- Explain a logical implementation sequence from an empty project.
- Show how frontend, backend, persistence and integrations connect, as applicable.
- Trace at least one complete request or user action.
- Explain important real code paths with relative file links and annotated excerpts.
- Cover configuration, error handling, testing, local execution and deployment where supported.
- Provide a small independent exercise and debugging guidance.

## Teaching rules

- Use plain English, define jargon and introduce concepts in dependency order.
- Comment code when introducing new functions, methods or concepts. Avoid redundant comments.
- Keep examples short, consistent and executable where feasible. Label illustrative or untested snippets.
- Use Markdown headings, lists, tables and fenced code blocks. Prefer portable Markdown; use Mermaid for architecture or sequence diagrams when useful.
- Never expose credentials or real secret values.
- Do not replace the project architecture with a hypothetical one without explicitly labeling it.
- Cite project paths for implementation-specific statements.
- End with a concise learning summary and a self-check list.
