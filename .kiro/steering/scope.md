# Scope rules
- Only read and modify files inside this repository.
- Never push to `main`; create a feature branch and open a PR with `gh pr create`.
- Do not change CI/CD config, secrets, or `.envrc` without asking.
- Ask before deleting files or running destructive commands.

# Secrets and local state
- Never read, print, quote or summarize anything under `.kirocrew/` or `.envrc`. They hold local keys, tokens, logs and databases.
- Never stage ignored files. Do not use `git add -f`, `git add --force`, `git add -A`, `git add --all` or `git add .`; add files by name.
- Never put secrets, tokens or credential-looking values in code, commit messages, PR bodies or comments.
