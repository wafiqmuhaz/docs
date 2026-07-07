# Indo Caris International — Documentation Hub

> **Single source of truth** for technical, business, design, research, project,
> and operational documentation.

This repository is the central document store for Indo Caris International.
Every completed work product from any agent (human or AI) **must** be committed
and pushed here. No exceptions.

---

## Quick Start

```bash
# Clone the repo
git clone https://github.com/wafiqmuhaz/docs.git
cd docs

# Explore the structure
ls -la
```

---

## Repository Structure

```
docs/
├── 000-ARCHIVE/          # Deprecated / historical documents
├── 010-GUIDES/           # Conventions, workflows, SOPs, templates
│   ├── NAMING_CONVENTION.md
│   ├── COMMIT_STANDARD.md
│   └── UPLOAD_WORKFLOW.md
├── 020-TECHNICAL/        # Architecture, API, deployment, security
├── 030-BUSINESS/         # Proposals, contracts, pricing, reports
├── 040-DESIGN/           # Brand, mockups, design system
├── 050-RESEARCH/         # Market research, competitive analysis
├── 060-PROJECTS/         # Per-client project documentation
├── 070-OPERATIONS/       # Workflows, templates, checklists
└── 080-MARKETING/        # Brand guidelines, content, campaigns
```

Each section has its own `README.md` with templates and guidelines.

---

## Key Rules

| Rule | Detail |
|------|--------|
| **Every deliverable is committed** | No work product lives outside this repo. |
| **Commit messages follow a standard** | `type(scope): summary` — see `010-GUIDES/COMMIT_STANDARD.md`. |
| **File names are consistent** | Predictable and searchable — see `010-GUIDES/NAMING_CONVENTION.md`. |
| **AI agents add a trailer** | Every AI-authored commit ends with `Co-Authored-By: Claude <noreply@anthropic.com>`. |
| **Push on completion** | Commit and push as soon as a task is done. |

---

## Who This Is For

- **AI Agents** — primary automation contributors; follow `010-GUIDES/UPLOAD_WORKFLOW.md`
- **Engineering Team** — architecture, code standards, deployment docs
- **Business Team** — proposals, client reports, contracts
- **Design Team** — mockups, brand assets, design system
- **Project Managers** — project plans, roadmaps, meeting notes
- **All Contributors** — anyone producing documentation

---

## Related

| Resource | Link |
|----------|------|
| Company repository | [github.com/wafiqmuhaz/docs](https://github.com/wafiqmuhaz/docs) |
| Naming conventions | `010-GUIDES/NAMING_CONVENTION.md` |
| Commit standards | `010-GUIDES/COMMIT_STANDARD.md` |
| Upload workflow | `010-GUIDES/UPLOAD_WORKFLOW.md` |

---

*Maintained by the Indo Caris International team.*
