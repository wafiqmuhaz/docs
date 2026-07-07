# 060-PROJECTS — Per-Client & Internal Project Documentation

## Structure

```
060-PROJECTS/
├── _TEMPLATE/           # Copy this for new projects
│   ├── README.md
│   ├── REQUIREMENTS.md
│   ├── ROADMAP.md
│   └── MEETING-NOTES/
│       └── YYYY-MM-DD-topic.md
├── client-project-name/ # One folder per project
└── internal-tool-name/
```

## Rules

- **One folder per project** — kebab-case, lowercase.
- **Start from the template** — copy `_TEMPLATE/` for every new project.
- **Meeting notes** — filename format `YYYY-MM-DD-topic.md`.
- **No client-specific data in root README** — use the project's own README.

## Adding a new project

1. Copy `_TEMPLATE/` to `060-PROJECTS/<project-name>/`
2. Fill in the README, requirements, and roadmap
3. Commit with `feat(project): add <project-name> project docs`
