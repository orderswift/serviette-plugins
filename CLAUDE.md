## Git and pull requests

- This repo only allows "Rebase and merge". Never put a merge commit on a PR branch:
  GitHub cannot rebase a branch that contains one, and shows "Merge conflicts".
- Keep PR branches linear: rebase onto the latest main instead of merging main in.
- If a branch's PR has already been merged (the remote branch may be deleted), restart the
  branch from the latest main and cherry-pick only the unmerged commits. Don't re-push old history.
- Before opening or updating a PR, check the diff against main contains only the intended change.
- You may force-push `claude/*` branches, with --force-with-lease, and only those. Never force-push main.
- After pushing a branch, open a PR for it without asking for further approval.
- When opening a PR, use the pull request template at the end of this file as its description.
- Once a PR is open, watch it and fix any test failures as far as you can, without asking for
  further approval. If you can't fix a failure, say so.
- Never merge a PR (or enable auto-merge) without explicit approval.

## Pull request template

This is a copy of the template in the `orderswift/.github` repo, which Claude can't access because
its name starts with a dot. If that template changes, update this copy to match.

```markdown
<!--
Thanks for the PR! Please fill in the sections below.
Delete any section (or line) that doesn't apply, but don't leave template text behind.
Keep the PR focused: one logical change per PR makes it easier to review and to revert.
-->

## Summary

<!-- What does this PR do, and why? Lead with the "why": the problem or goal, then the approach. -->

## Related issues

<!-- Use a closing keyword so the issue closes on merge: "Closes #123", "Fixes orderswift/api#45".
     Use "Refs #123" if the PR only partly addresses it. Write "None" if there's no issue. -->

Closes #

## Type of change

<!-- Tick all that apply. -->

- [ ] Bug fix (non-breaking change that fixes an issue)
- [ ] New feature (non-breaking change that adds functionality)
- [ ] Breaking change (existing behaviour, API contract or data changes in a way that affects consumers)
- [ ] Refactor / cleanup (no behaviour change)
- [ ] Performance improvement
- [ ] Tests only
- [ ] Documentation only
- [ ] Build, CI or dependency update
- [ ] Chore / other

## Changes

<!-- A short list of the notable changes, especially if the diff is large. Link to the relevant files or commits where helpful. -->

-

## Screenshots / recordings

<!-- For UI changes: before/after screenshots or a short recording, covering mobile and desktop widths where relevant.
     For API changes: an example request/response. Delete this section if not applicable. -->

| Before | After |
| ------ | ----- |
|        |       |

## How was this tested?

<!-- Describe what you did to verify the change: automated tests added or updated, and manual steps a reviewer can follow to reproduce.
     Include the environment (local, staging) where relevant. -->

- [ ] Unit / feature tests added or updated
- [ ] Tested manually (steps below)

**Steps to verify:**

1.

## Risk, rollout and rollback

<!-- Tick and explain anything that applies. Delete this section for trivial changes. -->

- [ ] Includes a database migration (is it backwards compatible? safe to run before the code deploys?)
- [ ] Requires new or changed environment variables / config / secrets
- [ ] Requires a coordinated release with another repo (name it and link the PR): <!-- e.g. orderswift/api#123 -->
- [ ] Behind a feature flag
- [ ] Changes an API contract (endpoint, payload, status code) that other apps consume
- [ ] Touches payments, auth, permissions or personal data (extra care needed in review)

**Rollback plan:** <!-- e.g. "Revert this PR", "Disable flag X", "Migration is reversible via `artisan migrate:rollback`" -->

## Checklist

- [ ] I have reviewed my own diff and removed debug code, commented-out code and stray `TODO`s
- [ ] The PR title is clear and describes the change (e.g. `Add refund endpoint for cancelled orders`)
- [ ] Linting, formatting and static analysis pass locally (e.g. `pint` / `phpstan` for PHP, `eslint` / `prettier` / `tsc` for TypeScript)
- [ ] All tests pass locally and in CI
- [ ] I have added or updated tests that cover this change
- [ ] I have updated documentation (README, `docs/`, API docs, changelog) where needed
- [ ] No secrets, credentials or personal data are included in the code, logs or screenshots
- [ ] Accessibility and error / empty / loading states have been considered (UI changes)

## Notes for reviewers

<!-- Anything that will help the review: where to start, areas you're unsure about, trade-offs and alternatives considered, follow-up work planned. -->
```
