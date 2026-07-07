# File Naming Convention

> *Version 1.0 — Indo Caris International Documentation Standards*

---

## 1. Purpose

This document defines the naming rules for all files and directories in this repository. Consistent naming makes documentation predictable, searchable, and machine-friendly — both for human contributors and AI agents.

---

## 2. General Principles

| Principle | Rule |
|-----------|------|
| **Clarity** | Names must be self-explanatory without opening the file. |
| **Consistency** | Same type of content → same naming pattern. |
| **Searchability** | Use meaningful keywords. Avoid abbreviations unless universal. |
| **ASCII only** | Use only `A-Z`, `a-z`, `0-9`, hyphens (`-`), and underscores (`_`). |
| **No spaces** | Never use spaces in file or directory names. |
| **No trailing punctuation** | No trailing dashes, dots, or underscores. |

---

## 3. Directory Naming

| Pattern | Example |
|---------|---------|
| **Category directories** — numbered prefix, uppercase, hyphen-separated | `020-TECHNICAL`, `030-BUSINESS` |
| **Subdirectories** — uppercase, hyphen-separated | `API-REFERENCE`, `MEETING-NOTES` |
| **Project-specific** — kebab-case, lowercase | `my-client-app`, `ecommerce-redesign` |
| **Templates** — prefixed with underscore | `_TEMPLATE` |

### Numbered prefix scheme

```
000-ARCHIVE       — Deprecated or historical docs
010-GUIDES        — Meta-documentation (conventions, workflows, SOPs)
020-TECHNICAL     — Architecture, APIs, deployment, security
030-BUSINESS      — Proposals, contracts, pricing, reports
040-DESIGN        — Brand, mockups, design system
050-RESEARCH      — Market research, competitive analysis, evaluations
060-PROJECTS      — Per-project documentation
070-OPERATIONS    — Workflows, templates, checklists
080-MARKETING     — Brand guidelines, content
```

Gaps are intentional — new top-level categories can be inserted without renumbering everything.

---

## 4. File Naming

### 4.1 Structured Documentation (guides, specs, standards)

Uppercase, hyphen-separated, `.md` extension:

```
DEPLOYMENT-GUIDE.md
API-AUTHENTICATION.md
CODE-REVIEW-CHECKLIST.md
```

### 4.2 Project / Client Files

Kebab-case, lowercase, `.md` or appropriate extension:

```
client-onboarding.md
ecommerce-platform-requirements.md
monthly-report-2026-06.md
```

### 4.3 Meeting Notes

Format: `YYYY-MM-DD-short-topic.md`

```
2026-07-07-sprint-planning.md
2026-07-10-client-kickoff.md
```

### 4.4 Templates

Prefixed with underscore:

```
_TEMPLATE/
├── README.md
├── REQUIREMENTS.md
└── ROADMAP.md
```

### 4.5 Asset Files

| Type | Format | Example |
|------|--------|---------|
| Images | `descriptive-name-{number}.png` | `architecture-diagram-v2.png` |
| Diagrams | `descriptive-name.{drawio,puml}` | `auth-flow.drawio` |
| PDFs | `descriptive-name-{date}.pdf` | `proposal-acme-2026-06.pdf` |
| Data | `dataset-name.{csv,json}` | `competitor-pricing-2026.csv` |

---

## 5. What to Avoid

| ❌  Avoid | ✅  Use Instead | Why |
|-----------|-----------------|-----|
| `final_v2_really.md` | `DEPLOYMENT-GUIDE.md` | Meaningless versioning in names |
| `notes.txt` | `2026-07-07-sprint-retro.md` | Not searchable |
| `my_doc (1).md` | `client-proposal-v2.md` | Auto-named duplicates |
| `CHECKLISTFORCODE.md` | `CODE-REVIEW-CHECKLIST.md` | Hard to parse |
| `../stuff/readme.md` | Section READMEs only | README only at directory root |

---

## 6. Automation & AI Compatibility

- All names are **regex-friendly**: `^[A-Z0-9][A-Z0-9-]+\\.md$` for structured docs
- Numbered prefixes allow **automated sorting** in any file browser
- Templates with underscore prefix are **easy to exclude** from searches: `find . -not -path '*/_*'`
- Kebab-case project names are **URL-safe** and **CI/CD friendly**
