# AGENTS.md

## Cursor Cloud specific instructions

This is a **documentation-only repository** containing a single `README.md` file (an AI/ML Pentesting Roadmap). There is no application code, no build system, and no services to run.

### Development workflow

- Edit `README.md` (the only tracked file)
- Lint with: `markdownlint README.md`
- Preview rendered HTML with Python: `python3 -c "import markdown; ..."`  or open in a browser

### Lint

```bash
markdownlint README.md
```

The existing `README.md` has pre-existing lint warnings (line-length, blanks-around-headings, table-column-style). These are in the upstream content and not regressions. When making changes, avoid introducing new lint errors beyond what already exists.

### Key facts

- No `package.json`, no `Dockerfile`, no `docker-compose`, no test suite
- Python 3 and Node.js are available in the environment for tooling
- `markdownlint-cli` is installed globally via npm
- The repo uses standard GitHub Markdown (GFM) with tables, emojis, and image references
