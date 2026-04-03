# CLAUDE.md — AI Assistant Guide for dhayes41/dhayes41

## Repository Purpose

This is a **GitHub profile repository** (`dhayes41/dhayes41`). GitHub automatically renders the `README.md` at the root of this repository on the user's public profile page at `https://github.com/dhayes41`. Its primary purpose is to serve as a personal landing page / introduction for the GitHub profile.

## Repository Structure

```
dhayes41/
├── README.md        # Rendered on the GitHub profile page (create/maintain this)
└── CLAUDE.md        # This file — guidance for AI assistants
```

The repository is intentionally minimal. Do not add source code, packages, or build tooling unless explicitly requested.

## Development Workflow

### Branching
- Default branch: `main`
- Feature/update branches follow the pattern: `claude/<short-description>-<id>`
- Always develop on the designated branch and push before creating a PR

### Making Changes
1. Edit `README.md` (and optionally other markdown/asset files)
2. Commit with a clear message describing what changed and why
3. Push to the feature branch: `git push -u origin <branch-name>`
4. Open a pull request targeting `main` only when asked by the user

### Commit Style
- Use present-tense, imperative messages: `Add skills section`, `Update bio`, `Fix broken badge link`
- Keep messages concise (under 72 characters for the subject line)
- No need for detailed commit bodies for simple content edits

## Key Conventions

### README.md Guidelines
- Written in **GitHub-Flavored Markdown (GFM)**
- Keep it readable in both rendered and raw form
- Prefer relative links for any assets stored in the repo (e.g., images)
- Shields/badges should use `shields.io` or equivalent static badge services
- Avoid embedding secrets, tokens, or sensitive personal information

### What Belongs Here
- Bio / introduction text
- Skills, technologies, or areas of interest
- Links to projects, blog, social profiles
- GitHub stats widgets (e.g., `github-readme-stats`)
- Contact information (email, LinkedIn, etc.)

### What Does NOT Belong Here
- Source code or application logic
- `node_modules`, build artifacts, or binary files
- CI/CD pipelines beyond simple profile badge updates
- Secrets or API keys of any kind

## AI Assistant Instructions

- **Primary file to maintain**: `README.md`
- **Do not** introduce new directories, package files, or build systems unless explicitly requested
- **Do not** commit or push changes without user confirmation if the change is cosmetic or ambiguous
- When generating profile content, keep the tone professional yet personable
- Always respect existing content structure; prefer targeted edits over full rewrites unless asked
- If asked to "update" the profile, read the current `README.md` first before making changes
