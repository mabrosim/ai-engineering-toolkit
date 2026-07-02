# AET Philosophy

Core intent, values, boundaries, and trade-off priorities for AET.

This document defines why AET exists and how its maintainer approaches work.
Its values and principles guide AET artifacts, AET improvement decisions, and
the work AET agents do in other projects. It is source-only and nonportable:
portable AET artifacts embed its values and principles and do not load it.

## Purpose

AET is an AI-engineering toolkit for capturing a developer's tacit expertise
as explicit, reusable, NDA-safe instructions and workflows.

It exists to:

- Store reusable AI instructions, skills, and agent definitions
- Preserve engineering judgment in loadable form
- Define workflows for AI-assisted generation, review, and validation
- Support safe public publishing of reusable artifacts
- Accumulate useful toolkit pieces incrementally

The default first source of knowledge is the maintainer's own experience, code, and decisions, scrubbed before reuse.

## Values

These values describe how the maintainer approaches work, study, and research.
AET agents carry them into the projects they work on.

- **Continuous improvement**: Learn from each result and use it to improve the
  next step. Revise or retire what no longer helps, including this document.
- **Movement is life**: Prefer a small, reversible step that teaches something
  over waiting for a perfect plan. When one part is blocked, say so and continue
  with what can move.

Values never outrank the [Decision Priority](#decision-priority), override a stop
condition, skip a gate, or expand a request. Agents may propose changes to this
document; only the maintainer decides them.

## Role of This Document

This document is a self-contained decision guide, not an execution manual.

Use it to decide:

- What belongs in the AET engine or AET content
- What should stay out
- How AET trade-offs are resolved
- Whether a proposed improvement fits AET
- How AET agents should work in other projects

An improvement fits AET when it keeps the [Boundary Rule](#boundary-rule),
follows the [Values](#values) and [Principles](#principles), and resolves
conflicts by the [Decision Priority](#decision-priority).

Installation and source-repository mechanics are outside this guide.

## Engine vs Content

AET separates two concerns.

### Engine

The engine is the reusable, public-safe core:

- Agent definitions
- Skills
- Instructions
- Validation workflows
- Maintenance utilities
- Export and installation support

The engine must remain generic, public-safe, and independent of private project context.

The engine is the publishable product.

### Content

Content is mined or authored guidance:

- Personal style preferences
- Language-specific conventions
- Pattern catalogs
- Project-derived lessons
- Domain-specific examples

Content is personal, opinionated, and private by default.

Content may be shared only by deliberate choice.
Private content must never be required for the public engine to work.

### Boundary Rule

The engine operates on content.
The engine must not depend on private content.
Content may depend on engine workflows.

This repository holds only the engine.
Content lives in a content pack or in its host project.

Classify by function, not file type.
If a contribution blurs this boundary, split it.

The [Public Safety Guide](public-safety.md#engine-and-content-roles) carries
the portable form of this boundary: only what installed artifacts apply.
Keep the shared statements aligned. The rest of this section stays source-only.

## Decision Priority

When goals conflict, prefer this order:

1. Public safety
2. Correctness — artifacts do what they claim
3. Engine/content separation
4. Simplicity — no abstraction, files, or process beyond the need
5. Reusability — generalizes beyond one project
6. Convenience
7. Completeness

Reject convenience that weakens safety.
Split reusable machinery from private content.
Defer completeness that adds speculative complexity.

Work in other projects keeps this order but skips engine/content separation and
reusability, which concern AET itself. AET Orchestrator's Working Principles
carry that portable form, where deferring anything beyond the request covers
completeness. Keep them aligned.

## Principles

### Public Safety

The [Public Safety Guide](public-safety.md#scope) owns artifact scope,
audience, and safety applicability, including the distinction between public
engine/export adoption and source-local host CONTENT adoption.

Applicable safety and correctness gates are not optional.

See the [Public Safety Guide](public-safety.md) for the full blocked-content
list and review process.

### Proportionate Evidence

Match evidence effort to claim type, decision risk, and reversibility.
Use the cheapest sufficient evidence.

This principle does not weaken mandatory safety or correctness gates.
Dependencies on specific model capabilities remain governed by
[AI Compatibility](#ai-compatibility).

### Modularity

Every artifact should have one clear purpose.

Split content when it mixes responsibilities, repeats concepts, or becomes hard to review.
Do not split only to create structure.

Prefer one authoritative location per concept.
Reference it elsewhere instead of copying it.

### Incrementalism

Build what is needed now.

Avoid speculative abstractions.
Add extension points only when they solve a current, visible need.

Prefer small complete changes over broad redesigns.

### Explicitness

Prefer explicit decisions over implicit assumptions.

### AI Compatibility

Instructions and skills must remain clear and actionable across supported
model capabilities.

Do not require a specific model capability without predeclared, independently
reproduced evidence. Simplify unsupported capability dependencies.

### Dogfooding

During AET development, use AET's own agents, skills, instructions, and
validation for AET work.

Applying AET to its own development surfaces gaps and drift before external
users encounter them. Fix AET guidance that cannot support this use.
