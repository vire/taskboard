---
name: setup-team
description: Choose the agent team for a taskboard clone - which roles (coordinator, implementer, tester, reviewer, consultant), and each role's CLI, model, effort and count, plus the review label names - by asking the user, then save it to .taskboard/team.json through the taskboard helper. Use when the user runs /taskboard:setup-team, asks to set up, pick or change the team, roles or models for the taskboard, or asks which team the board uses.
---

# Set up the team

The team is one JSON file per clone, `.taskboard/team.json`, shared by every worktree and every named board. Without it the built-in team applies. You ask, the helper validates and writes. Never write the file yourself.

## Run the helper

```sh
python3 <directory of this SKILL.md>/../taskboard/taskboard.py team [...]
```

From the clone, `python3 .taskboard/tb team [...]` does the same once the board exists.

| Command | Use |
|---|---|
| `team` | The effective team as JSON: `team.json`, else the built-in team |
| `team --builtin` | The built-in team, ignoring `team.json`. Customizing starts here |
| `team --preview FILE` | Validate a candidate (`-` reads stdin). Prints the exact bytes `--save` writes, a diff against `team.json` or `no change`, and last `expect: <sha256\|absent>` |
| `team --save FILE --expect <value>` | Write the candidate, only if `team.json` still matches the `expect:` value |

## Without interaction

If AskUserQuestion is not available, or this run has nobody to answer (a `-p` run, a loop), print `team` and stop. Write nothing. If `team` exits 1, show its message: an invalid `team.json` is an error to report, never a reason to fall back to defaults.

## Steps

1. Run `team`. If it fails, show the message and stop. Note whether `.taskboard/team.json` exists.
2. Ask call 1. **Default team**: the candidate is `team --builtin`, go to step 4. **Customize**: step 3. **Cancel**: stop, nothing written.

   ```text
   Call 1
   [Team] Which team should this repository use?
     Default team | Customize | Cancel
   ```

3. **Customize.** Start from `team --builtin`. The coordinator always stays.

   ```text
   One call
   [Roles] Which roles should join the coordinator?
     Implementer | Tester | Reviewer | Consultant
   [Approved] Which label marks approval?
     ai-approved | approved
   [Changes] Which label marks open blockers?
     ai-request-changes | ai-changes-requested
   [Approval] May agents set the approval label?
     No | Yes
   ```

   Roles is the only `multiSelect: true` question. Drop the roles not chosen; keep the rest in built-in order: coordinator, implementer, tester, reviewer, consultant. Approved and Changes set `review_labels.approved` and `.changes`; Approval sets `agent_may_set_approved` (`No` is `false`). Then ask one call per kept role, coordinator included, in that order:

   ```text
   One call per role
   [Model] Which CLI and model should the <role> use?
     codex/gpt-6.2-sol | codex/gpt-6.3-astra | codex/gpt-6.1-terra | claude/sonnet
   [Effort] What reasoning effort should the <role> use?
     Medium | High | Low | Xhigh
   [Count] How many <role>s should start?
     1 | 2
   ```

   Ask Count only for the implementer and the reviewer. For each question, put the role's current built-in value first and add ` (current)` to its label. Model splits at the first `/` into `runtime` and `model`. Effort is lowercased. Count sets `default`. Every other field, escalation and `review_command` included, stays as built in.

   **Other** (free text): trim it. Accept a `runtime/model` pair whose runtime is `codex` or `claude` and whose model has no spaces (`claude/opus`), an effort of `low`, `medium`, `high` or `xhigh`, a count within the role's `max`, a label name without spaces, or for Roles a comma-separated list of `implementer`, `tester`, `reviewer`, `consultant` (merged with the checked options, duplicates dropped). Anything else: say why and ask only that question again. Team and Approval take only their listed choices. Free text never authorizes a write.

4. **Preview.** Pass the candidate JSON to `team --preview -` on stdin. If it exits 1, the candidate is wrong: fix what the message names, or go back to the question it came from. Show the user the printed file. If a `team.json` exists, also show the diff. If the output says `no change`, say so and stop. Keep the `expect:` value.
5. **Confirm.** Ask the matching final call:

   ```text
   Final call for a new file
   [Save] Write this team to .taskboard/team.json?
     Write file | Customize | Cancel
   ```

   ```text
   Final call for an existing file
   [Replace] Overwrite .taskboard/team.json with the file shown?
     Overwrite | Customize | Cancel
   ```

   **Customize** goes back to step 3. **Cancel**, a dismissed question or lost interaction writes nothing.
6. **Save.** Only after **Write file** or **Overwrite**: `team --save - --expect <value from step 4>`, with the same candidate on stdin. If it says `team.json changed since the preview`, another agent wrote in between: run step 4 again and ask again. Report the path and sha256 it prints.

## Plan overrides

Setup writes only `team.json`. A plan that needs a different count or model gets a small file beside its board, written by hand, for example `.taskboard/team-P-001.json` (`.taskboard/boards/<name>/team-P-001.json` on a named board):

```json
{"version": 1, "roles": {"implementer": {"default": 2}}}
```

Only `default`, `runtime`, `model`, `effort` and `escalation` may change there. Check it with `team --plan P-001`. `new` archives and removes plan overrides.
