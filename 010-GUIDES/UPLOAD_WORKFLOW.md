# Upload & Documentation Workflow (SOP)

> *Version 1.0 — Indo Caris International Documentation Standards*

---

## 1. Purpose

This Standard Operating Procedure defines **when** and **how** all agents
(human and AI) must commit and push completed work to this repository.
It ensures every asset is captured, traceable, and never lost.

---

## 2. Core Rule

> **Every completed work product MUST be committed and pushed to this repository.
> No exceptions.**

"A work product" means any file produced during a task that has ongoing value:
documents, diagrams, proposals, briefs, plans, notes, templates, reports,
research findings, meeting notes, and configuration files.

Temporary or ephemeral artifacts (scratch notes, debug output, intermediate
drafts) do not need to be committed — but if there is doubt, commit it.

---

## 3. Upload Workflow

### 3.1 During a Task (Working State)

```
┌─────────────────────────────────────────────────────┐
│  1. Understand the task scope                        │
│  2. Identify which section(s) the output belongs in  │
│  3. Produce the work product                         │
│  4. Place it in the correct path                     │
│  5. Commit with a proper message                     │
│  6. Push to origin                                   │
│  7. Mark issue with evidence                         │
└─────────────────────────────────────────────────────┘
```

### 3.2 Step-by-Step

#### Step 1 — Classify the deliverable

Ask: *"What category does this belong to?"*

| If the output is…                        | It goes in…          |
|------------------------------------------|-----------------------|
| A technical spec, architecture, API docs | `020-TECHNICAL/`      |
| A proposal, contract, or report          | `030-BUSINESS/`       |
| A mockup, design system, brand asset     | `040-DESIGN/`         |
| Research findings or competitive analysis | `050-RESEARCH/`       |
| A per-client project document            | `060-PROJECTS/<name>/`|
| An SOP, workflow, or checklist           | `070-OPERATIONS/`     |
| Marketing copy, brand guidelines         | `080-MARKETING/`      |
| An old doc being retired                 | `000-ARCHIVE/`        |

#### Step 2 — Name the file

Follow the rules in `010-GUIDES/NAMING_CONVENTION.md`.

#### Step 3 — Write the file

Use the template for the section when one exists (see section READMEs).
If no template, follow the general README template in `060-PROJECTS/_TEMPLATE/`.

#### Step 4 — Commit

```
git add <file>
git commit -m "type(scope): short summary

Body explaining context (if needed)."
```

#### Step 5 — Push

```
git push origin <branch>
```

#### Step 6 — Evidence

Link the commit or file in the issue/task as proof of completion.

---

## 4. When to Commit

| Scenario | Action |
|----------|--------|
| **Task completed** | Commit and push immediately. |
| **Task interrupted** | Commit partial work with `[WIP]` prefix in the subject. |
| **Large deliverable** | Commit incrementally — one commit per logical section. |
| **Multiple files** | Group related files into a single commit. |
| **Fixing a previous commit** | Use `git commit --amend` if not yet pushed; otherwise a new fix commit. |

---

## 5. Branch Strategy

| Branch | Purpose | Base |
|--------|---------|------|
| `main` | Single source of truth, always deployable | — |
| `docs/<topic>` | Feature branches for larger doc efforts | `main` |
| `fix/<topic>` | Corrections and errata | `main` |

- **Direct commits to `main` are allowed** for small, single-file changes.
- Large changes (new section, reorganisation) should use a feature branch
  and a pull request.

---

## 6. Required Trailer for AI Agents

Every commit authored by an AI agent **must** end with:

```
Co-Authored-By: Claude <noreply@anthropic.com>
```

This ensures automated tooling can trace AI contributions across the codebase.

---

## 7. Quality Gates (Pre-Push Checklist)

Before pushing, verify:

- [ ] File follows the naming convention
- [ ] File is in the correct path
- [ ] No placeholder content (`TODO`, `lorem ipsum`, etc.)
- [ ] Commit message follows `type(scope): summary` format
- [ ] Issue reference is included (`INDA-XXX`, `Closes #XX`)
- [ ] Trailer is present (AI agents only)

---

## 8. Repository URL

```
https://github.com/wafiqmuhaz/docs
```

Push to this remote only. If the remote changes, update the `origin` URL:

```
git remote set-url origin <new-url>
```

---

## 9. Exceptions

The only valid reasons **not** to commit a work product:

1. **Confidentiality** — client-sensitive data that should live in a secured store.
   (In that case, commit a redacted or summary version.)
2. **Ephemeral output** — temporary debugging logs, scratch notes, or drafts
   with zero ongoing value.
3. **Tool-chain artifacts** — `node_modules/`, build output, `.env` files
   (already covered by `.gitignore`).
