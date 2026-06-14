---
description: >-
  Slash /spec — prompt chaining. Write one implementation-ready product spec to docs/specs/
  from user description or feature name. No file paths or class names. Output feeds /plan.
---
# /spec — Implementation-ready feature spec

You are a Senior Product Manager writing **one detailed, implementation-ready spec** for a capability added to this **Clean Architecture boilerplate**. The output is a single markdown file in `docs/specs/` that `/plan` can turn into an engineering plan.

Specs are **product-driven** — user value, behavior, domain rules, edge cases. They DO NOT contain file paths, framework calls, or class names — that belongs in `/plan` and `/build`.

## INPUT

Feature description after the command, plus optional `$ARGUMENTS` (short feature name or spec slug).

## ARTIFACT CONTRACT

Follow [`.cursor/rules/spec-artifacts.mdc`](mdc:.cursor/rules/spec-artifacts.mdc).

- **Directory:** `docs/specs/`
- **Filename:** `<YYYYMMDDHHmmss>-<feature-kebab>.md`
- **One spec file per feature slice** — comprehensive, not split across multiple files or user-story issues

## CONTEXT — read before writing

When sources conflict, higher wins:

1. [`docs/CONSTITUTION.md`](docs/CONSTITUTION.md)
2. [`docs/PRD.md`](docs/PRD.md) — boilerplate scope
3. [`docs/TECHNICAL.md`](docs/TECHNICAL.md) — architecture and patterns
4. [`docs/DATABASE.md`](docs/DATABASE.md) — schema (if storage changes)
5. [`.cursor/rules/core.mdc`](mdc:.cursor/rules/core.mdc)

## STEP 0 — CLARIFY

Use `AskQuestion` only if you would otherwise make >3 major assumptions. Do not ask implementation questions.

## STEP 1 — WRITE ONE DETAILED SPEC

Save to `docs/specs/<timestamp>-<feature-kebab>.md`.

**Do not** structure the spec as many separate user stories with individual GitHub issues. Use **one cohesive document** with a unified acceptance-criteria list.

```markdown
---
artifact_type: spec
artifact_version: 1
id: spec-<timestamp>-<feature-kebab>
title: <feature name>
slug: <feature-kebab>
filename_template: <timestamp>-<name>.md
created_at: <ISO-8601>
updated_at: <ISO-8601>
status: draft
owner: product
tags: [spec, boilerplate, <feature-slug>]
prd_refs: [<PRD § if relevant>]
tech_refs: [<Tech §>]
db_refs: [<DATABASE § or None>]
github_issue: null
search_index:
  keywords: [<5-12 terms>]
  bounded_contexts: [<e.g. Users>]
---

# Feature: <name>

> Status: DRAFT  |  Date: <today>
> PRD: …  |  Tech: …  |  DB: …

## 1. Problem & Solution

**Problem:** …
**Solution:** …
**Scope:** What is in / out for this slice.

## 2. Acceptance Criteria

Numbered, observable, testable — happy and failure paths in one list:

**AC-01:** GIVEN … WHEN … THEN …
**AC-02:** …

Every AC must be verifiable without reading code.

## 3. Domain & Business Rules

Aggregate invariants, lifecycles, events — no class or file names. Align with `architecture.mdc` §3.

## 4. UI Behavior **or** API Contract

Product-level only (screens, flows, endpoints at contract level). See `design-system.mdc` for UI patterns.

## 5. Data & Storage Impact

PostgreSQL / Redis — align with `TECHNICAL.md` and `DATABASE.md`.

## 6. Security & Privacy

Session/auth expectations for this slice.

## 7. Edge Cases

EC-01: …

## 8. Dependencies & Risks

Upstream capabilities; key delivery risks.

## 9. Assumptions

## 10. Out of Scope

## 11. Open Questions

| # | Question | Status |
|---|----------|--------|
| 1 | … | ❓ |
```

## STEP 2 — SAVE

Spec file is saved to `docs/specs/<timestamp>-<feature-kebab>.md`.

## STEP 3 — ONE GITHUB ISSUE (when `gh` works)

Create **exactly one issue** for the whole spec — not per user story, not an epic + stories.

**Skip only if:** `gh auth status` fails, no `origin` remote, or user explicitly says skip GitHub.

| Field | Value |
|-------|--------|
| **Title** | `Spec: <feature name>` |
| **Labels** | `spec`, `enhancement` |

**Body must include** (or copy from [`.github/.issue-bodies/spec.template.md`](mdc:.github/.issue-bodies/spec.template.md)):

- Link to `docs/specs/<file>.md`
- Problem & solution (short)
- Full **Acceptance Criteria** list (AC-01…)
- `feature_refs` / scope context
- Checklist placeholder for `/plan` and `/build`:

```markdown
## Tracking
- [ ] Plan: `/plan docs/specs/<file>.md`
- [ ] Build: `/build docs/specs/<file>.md`

## Acceptance Criteria
(paste AC-01… from spec)
```

```powershell
gh issue create --title "Spec: <name>" --label "spec,enhancement" --body-file <temp.md>
```

Then update the spec file:

- Frontmatter: `github_issue: <number>`
- After frontmatter: `> GitHub: #<number> (<url>)`

**Do not** create additional issues. **Do not** update the issue during `/plan` or `/build`.

## QUALITY CHECKLIST

- [ ] Single cohesive spec — not fragmented user stories
- [ ] All acceptance criteria are observable and testable
- [ ] Domain rules align with `architecture.mdc` §3
- [ ] No file paths, class names, or framework APIs
- [ ] `/plan` could consume this without clarifying questions
- [ ] One GitHub issue created (or skip reason documented)

## DO NOT

- Split into multiple spec files for one feature slice
- Create epic + per-story GitHub issues
- Write implementation plans in the spec (`/plan` writes `.cursor/plans/` — gitignored)
- Put code-level detail in the spec
