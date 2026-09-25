# regulatory

Demo repository hosting **templates for regulatory documentation** of a software product that spans
multiple Git repositories. This repository is the single source of truth for *what* has to be documented.
The actual documentation of a product is written in a **fork** of this repository.

## Repository Layout

```
template/                     # upstream-owned – NEVER edited downstream
├── CHANGELOG.md              # template versions
├── operations-concept/       # "Betriebskonzept": how the product is run in production
│   ├── 00-document-control.md
│   ├── 01-introduction.md
│   └── …                     # one Markdown file per chapter
└── test-concept/             # "Testkonzept" / test plan (cf. ISO/IEC/IEEE 29119-3)
    └── …
documents/                    # downstream-owned working directory – the filled-in documents live here
```

### Document types

| Template | German term | Content |
|----------|-------------|---------|
| `operations-concept` | Betriebskonzept | System overview, deployment, roles, monitoring, backup/recovery, incident, change & release, security, decommissioning |
| `test-concept` | Testkonzept | Test scope, risk-based strategy, test levels across repositories, environments, entry/exit criteria, defects, traceability, reporting |

### Template conventions

- **One chapter per file**, prefixed with a two-digit number that defines the order.
- **Instruction blocks** are HTML comments starting with `<!-- INSTRUCTION`. They describe the purpose of a
  chapter and what must be documented. They are invisible in rendered Markdown, so they are **kept** in the
  filled-in documents – this lets reviewers compare the content with the requirement and makes template
  updates easy to spot in diffs.
- **Placeholders** are written as `{{…}}` and must all be replaced. Find leftovers with
  `grep -rn '{{' documents/`.
- Diagrams use Mermaid so they stay diffable.

## Process

```mermaid
flowchart LR
    up[Upstream repo<br/>template/ maintained] -->|fork| down[Downstream fork<br/>per product]
    down -->|copy template| work[documents/&lt;type&gt;/<br/>filled in via PRs]
    up -->|template update + CHANGELOG| sync[Sync fork]
    sync -->|template/ changes only<br/>no conflicts| down
```

1. **Fork** this repository for the product.
2. **Initialise** a document in the fork by copying its template into the working directory:
   ```sh
   cp -r template/operations-concept documents/
   cp -r template/test-concept documents/
   ```
3. **Fill in** the chapters in `documents/` via pull requests. Review and approval of the PR is the
   approval record; revisions are summarised in `00-document-control.md`.
4. **Sync** when the templates change upstream (GitHub "Sync fork" or `git fetch upstream && git merge upstream/main`).
   Because downstream never touches `template/` and upstream never touches `documents/`, the merge is always
   conflict-free.
5. **Adopt the changes**: read `template/CHANGELOG.md`, inspect what changed with
   `git diff <previous-sync-commit> -- template/`, update the affected chapters in `documents/` and bump the
   template version in `00-document-control.md`. Copy newly introduced chapter files over from `template/`.

### Rules

| Area | Upstream (this repo) | Downstream (fork) |
|------|----------------------|-------------------|
| `template/` | edited, versioned in `CHANGELOG.md` | **read-only** |
| `documents/` | stays empty (`.gitkeep` only) | edited |

## Contributing to the templates

Change the template files, add an entry with a new version to `template/CHANGELOG.md`, and open a PR.
Removing or renaming chapter files is a breaking change (major version), because downstream documents
refer to them.
