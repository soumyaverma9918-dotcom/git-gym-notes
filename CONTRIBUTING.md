# Contributing to git-gym-notes

Thanks for practicing real team Git workflows here!

## Branch Naming

- `feat/<short-name>` — new feature or note section
- `fix/<short-name>` — bug or typo fix
- `chore/<short-name>` — setup, docs, or config updates

## Pull Request Flow

1. Pull the latest `main`:
   ```bash
   git switch main
   git pull origin main
   ```
2. Create a branch:
   ```bash
   git switch -c feat/my-change
   ```
3. Commit with a clear message. To credit a pair-programmer / teammate as a contributor:
   ```text
   feat: add search tips

   Co-authored-by: Teammate Name <email@users.noreply.github.com>
   ```
4. Push and open a Pull Request linking the relevant issue (`Closes #1`).
5. After review approval, merge and delete the branch.
