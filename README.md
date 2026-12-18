# git-gym-notes

Hands-on practice repository for real-world Git & GitHub team workflows — PR merges, collaborators, branch protection, merge conflicts, code reviews, reverts, cherry-picks, and releases.

## Mission Checklist

- [ ] **Mission 1:** Team Setup & Access Control
  - [x] Create public repository `git-gym-notes`
  - [x] Add `README.md`, `.gitignore`, and `CONTRIBUTING.md`
  - [ ] Add a collaborator (`Settings → Collaborators → Add people`)
  - [ ] Protect `main` branch (`Settings → Rules → Rulesets` or `Branches`)
    - Require a pull request before merging
    - Block force pushes
- [ ] **Mission 2:** Feature Branch → PR → Squash & Merge (Issue auto-close)
- [ ] **Mission 3:** Intentional Merge Conflict & CLI Resolution
- [ ] **Mission 4:** Review Feedback + `Co-authored-by` Contributor Credit
- [ ] **Mission 5:** Open-Source Contributor Flow (Fork → Upstream → PR)
- [ ] **Mission 6:** Production Bug — Revert PR & Cherry-Pick Hotfix
- [ ] **Mission 7:** Annotated Tag & GitHub Release

## Workflow Quick Rules

1. Never push directly to `main` once branch protection is enabled.
2. Create a short-lived branch per task (`feat/...`, `fix/...`, `chore/...`).
3. Reference issues in PR descriptions using `Closes #<issue-number>`.
4. Prefer clean commit messages (`type: short summary`).
