## Git and pull requests

- This repo only allows "Rebase and merge". Never put a merge commit on a PR branch:
  GitHub cannot rebase a branch that contains one, and shows "Merge conflicts".
- Keep PR branches linear: rebase onto the latest main instead of merging main in.
- If a branch's PR has already been merged (the remote branch may be deleted), restart the
  branch from the latest main and cherry-pick only the unmerged commits. Don't re-push old history.
- Before opening or updating a PR, check the diff against main contains only the intended change.
- You may force-push `claude/*` branches, with --force-with-lease, and only those. Never force-push main.
- After pushing a branch, open a PR for it without asking for further approval.
- Use the PR template from the `orderswift/.github` repo when opening a PR:
  <https://github.com/orderswift/.github/blob/main/pull_request_template.md>
- Once a PR is open, watch it and fix any test failures as far as you can, without asking for
  further approval. If you can't fix a failure, say so.
- Never merge a PR (or enable auto-merge) without explicit approval.
