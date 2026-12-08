# Agent rules

Not suggestions. They hold even when the moment seems to ask for the opposite - confirm, don't assume.

- **The merge is the user's call, every time.** Take a branch to green tests and hand it back; no agent merges to `main` here. An approval to commit, to push, or to fix is never an approval to merge. Opening and pushing a PR belongs to a task that asked you to ship something - a review or an edit on its own finishes with the changes ready for review, in the working tree.
- Open pull requests ready for review, never as drafts: `gh pr create` without `--draft`.
- After an agent reviews a pull request, label the PR by the review's blockers. Use `ai-request-changes` if any blocker is still open, otherwise `ai-approved`. Keep exactly one of the two labels on the PR: `gh pr edit N --add-label ai-approved --remove-label ai-request-changes`, or the reverse. If a label does not exist yet, create it with `gh label create`.
- **Open git worktrees under `.agents/worktrees/`** at the repo root. `/tmp` and system scratch dirs get reaped, and take uncommitted work with them.
- **Spec -> test -> code, in that order. Always.** Every behavior change follows the triad:
  1. **Spec** - write down the intended behavior before any test or code exists (in the issue, a plan doc, the top of the PR description, or the hand-back): concrete behavior, inputs/outcomes a test can check, and what is out of scope, taken from the task, never from the code.
  2. **Test** - write a test from the spec, run it on its own, and see it fail for the right reason before writing implementation code. Never write a new unit test after the implementation it covers. A bug fix is the same triad: the issue is the spec, the regression test reproduces it and fails on `main`, the fix makes it pass. Pure refactors keep the existing tests green and need no new spec.
  3. **Implementation** - write code only to make those tests pass, keeping each function at cognitive complexity 15 or less; split a function that grows past it into named helpers.
- **Punctuate with regular hyphens surrounded by spaces**, in code, comments and prose alike.
