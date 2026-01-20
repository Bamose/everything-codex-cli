# Contributing to Everything Codex CLI

Thanks for wanting to contribute. This repo is a community resource for Codex CLI users.

## What We're Looking For

### Skills
Workflow definitions and domain knowledge Codex can reuse:
- Language and framework best practices
- Testing strategies
- Architecture guides
- Domain-specific knowledge

### Global Rules
Clear, concise rules in `AGENTS.md` that apply to every Codex session:
- Security requirements
- Testing standards
- Coding style conventions

---

## How to Contribute

### 1. Fork the repo

```bash
git clone <repo-url>
cd <repo-dir>
```

### 2. Create a branch

```bash
git checkout -b add-new-skill
```

### 3. Add your contribution

**Skills** live under `skills/<skill-name>/SKILL.md`:

```
skills/
  my-skill/
    SKILL.md
    references/  # optional
    scripts/     # optional
    assets/      # optional
```

**Skill frontmatter** (required):

```markdown
---
name: my-skill
description: When and why to use this skill
---
```

### 4. Keep skills lean

- Put only the core workflow in `SKILL.md`.
- Move large examples or long references into `references/`.
- Avoid duplicating content across skills.

### 5. Submit a PR

```bash
git add .
git commit -m "Add my-skill"
git push origin add-new-skill
```

---

## Guidelines

### Do
- Keep instructions concise and actionable
- Use ASCII in files unless the content requires Unicode
- Test any scripts you add

### Don't
- Include secrets (API keys, tokens, passwords)
- Add duplicate or overlapping skills
- Create extra docs like README.md inside skills

---

Thanks for contributing.
