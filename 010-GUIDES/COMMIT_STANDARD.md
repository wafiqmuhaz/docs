# Commit Message Standard

> *Version 1.0 — Indo Caris International Documentation Standards*

---

## 1. Purpose

Consistent commit messages make our project history readable, traceable, and
automation-friendly. Every commit tells a story about **what** changed and
**why** — not just that it changed.

---

## 2. Format

```
<type>(<scope>): <short summary>

<optional body — explain why, not what>

<optional footer — references, breaking changes>
```

### 2.1 Subject line (72 characters max)

- Imperative mood ("Add", "Fix", "Update" — not "Added", "Fixes", "Updated")
- Capitalise the first word
- No trailing period

### 2.2 Body (wrap at 72 characters)

- Explain **motivation** and **context**, not just the mechanics
- Contrast with what existed before, if helpful

### 2.3 Footer

- Reference issues with `INDA-123`, `Closes #42`
- Mark breaking changes with `BREAKING CHANGE:`

---

## 3. Types

| Type     | Usage                                          |
|----------|------------------------------------------------|
| `docs`   | Documentation changes (primary type for this repo) |
| `feat`   | A new file, section, or template               |
| `fix`    | Correction of an error in existing documentation |
| `chore`  | Housekeeping — reorganisation, archiving, config |
| `refactor` | Restructuring without changing content        |
| `style`  | Formatting, typos, whitespace, lint fixes      |
| `test`   | Document test cases or validation scripts      |
| `perf`   | Performance-related documentation (e.g., benchmarks) |

---

## 4. Scopes

| Scope        | Repository section                               |
|-------------|--------------------------------------------------|
| `guides`    | `010-GUIDES/`                                    |
| `technical` | `020-TECHNICAL/`                                 |
| `business`  | `030-BUSINESS/`                                  |
| `design`    | `040-DESIGN/`                                    |
| `research`  | `050-RESEARCH/`                                  |
| `project`   | `060-PROJECTS/`                                  |
| `ops`       | `070-OPERATIONS/`                                |
| `marketing` | `080-MARKETING/`                                 |
| `archive`   | `000-ARCHIVE/`                                   |
| `meta`      | Repository-level or cross-section changes        |

---

## 5. Examples

### Standard documentation commit
```
docs(technical): add API authentication guide

Document the JWT-based auth flow including token refresh and
role-based access control for the backend services.

Closes INDA-45
```

### New template
```
feat(project): add project README template

Standardised template for all client project documentation,
covering requirements, timeline, and key contacts.
```

### Correction
```
fix(business): correct pricing tier in Q2 proposal

Updated the enterprise tier monthly rate from $299 to $249
to match the approved pricing sheet.
```

### Housekeeping
```
chore(archive): move outdated architecture docs to archive

Superseded by the microservices migration guide.
```

### Multiple scopes / blanket change
```
docs(meta): update README with new folder structure

Reflect the reorganised category layout and add quick-start
instructions for new contributors.
```

---

## 6. Rules for AI Agents

When committing as an AI agent, follow these additional rules:

1. **Every commit must reference an issue** — include `INDA-XXX` or `Closes #XX`
2. **Bulk changes** — one commit per logical change, not one giant commit
3. **Agent-authored** — end with the standard trailer:
   ```
   Co-Authored-By: Claude <noreply@anthropic.com>
   ```
4. **Never commit unverified work** — run a quick `git diff --stat` first

---

## 7. Enforcement

- The subject-line rules are enforced by a commit-msg hook (coming soon)
- Pull requests **must** have a clean commit history — no "fix typo" fixup commits
- Squash before merging unless each commit independently makes sense
