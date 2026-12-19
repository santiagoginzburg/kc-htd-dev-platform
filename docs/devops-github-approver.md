# Devops GitHub approver (future setup)

## Current state
- `devops` uses plain `gh` (Santiago's login) and posts its Stage 2 verdict with `gh pr comment`.
- It cannot formally approve: GitHub rejects approval from the PR author, and `dev` opens PRs as `santiagoginzburg`.
- `gh pr review*` is denied for `devops`. Santiago reviews and merges every PR.

## Goal
`devops` approves IaC PRs (`infra/`, `*.tf`, `terraform/`, `cloudformation/`) under its own GitHub account, so the approval is formal and can satisfy CODEOWNERS.

## Steps on GitHub and the machine
1. **Create the account.** Sign up a second GitHub user, e.g. `santiagoginzburg-devops`. Use a separate email (e.g. `you+devops@domain`) and enable 2FA.
2. **Give it access.** Repo Settings > Collaborators > Add people. Grant **Write**, then accept the invite from that account.
3. **Create its token.** As the devops account: Settings > Developer settings > Fine-grained tokens > Generate.
   - Resource owner: `santiagoginzburg`.
   - Repository access: only `kc-htd-dev-platform`.
   - Permissions: Pull requests read/write, Contents read, Metadata read.
   - Set an expiry (e.g. 90 days) and add a rotation reminder.
4. **Store the token outside the repo.**
   ```
   mkdir -p ~/.config/kc-htd && umask 077 && cat > ~/.config/kc-htd/devops-gh-token
   chmod 600 ~/.config/kc-htd/devops-gh-token
   ```
   Paste the token, then press Ctrl-D.
5. **Update `.github/CODEOWNERS`.** The last matching pattern wins, so keep Santiago on each line:
   ```
   *           @santiagoginzburg
   *.tf        @santiagoginzburg @santiagoginzburg-devops
   /infra/     @santiagoginzburg @santiagoginzburg-devops
   /terraform/ @santiagoginzburg @santiagoginzburg-devops
   ```
6. **Protect `main`.** Settings > Branches (or Rulesets):
   - Require a pull request, with 1 approval.
   - Require review from Code Owners.
   - Dismiss stale approvals on new commits.
   - Block force pushes.
   - Add required status checks if CI exists.

## Agent changes (do after steps 1-6)
7. Recreate `.kiro/bin/gh-devops`: a bash wrapper that reads the token from `~/.config/kc-htd/devops-gh-token` (override with `DEVOPS_GH_TOKEN_FILE`), refuses to run if the file is missing or group/other-readable, then runs `env -u GITHUB_TOKEN -u GH_ENTERPRISE_TOKEN GH_TOKEN="$TOKEN" gh "$@"`. Make it executable.
8. `.kiro/agents/devops.json`:
   - Use `.kiro/bin/gh-devops` for every GitHub command; deny bare `gh *`.
   - Allow `gh-devops pr view*`, `pr diff*`, `pr comment*`.
   - Set `gh-devops pr review*` to **ask**.
   - Deny `gh-devops pr merge*`, `auth*`, `api*`, and any command mentioning `devops-gh-token`.
   - Stage 2 prompt: if the PR diff matches the plan, `pr review --approve`; otherwise `--request-changes` and report PLAN_REJECTED.
9. `dev.json`, `reviewer.json`, `tester.json`: deny `.kiro/bin/*` and `*devops-gh-token*`.
10. `lead.json` Stage 2: "approve or request changes as the devops GitHub account".

## Verify
- Open a small `infra/` PR and let `devops` run Stage 2. The approval should show under the devops account, and the merge button should require both approvals.
- Run `ls -l ~/.config/kc-htd/devops-gh-token` and confirm mode `-rw-------`.
- Confirm the `ask` prompt appears for `gh-devops pr review`. Rule glob matching was not verified.

## Notes
- Santiago always merges. `devops` never merges, pushes or deletes.
- Rotate the token before it expires. If it leaks, revoke it in the devops account settings.
