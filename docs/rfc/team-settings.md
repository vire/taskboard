# RFC - Team settings for taskboard

**Proposal.** Ship one default team. Let the operator save a different team for the clone with `/taskboard:setup-team`. A plan can change just the settings it needs. Keep staffing decisions with one coordinator and merges with the human owner.

## Problem

The board records who claimed a task. It cannot tell the next agent which CLI and model to use, how many peers to expect or who verifies the result. The group example copies a kickoff line into a brief, repeats model choices in launch commands and divides coordination between two agents (`examples/implementer-group.md:55`, `examples/implementer-group.md:75`, `examples/implementer-group.md:122`).

An earlier setup kept lane lists, CLI arguments, polling intervals and a PR title filter in a per-plan env file. A script started implementer, reviewer and steward loops. Lane changes required editing an external queue. The model name copied into review headers could go stale.

A shared prompt paired a one-line role selector with a staffing and escalation table. Operators still entered plan details manually. Keep scope, tickets and acceptance criteria on the board.

## Settings and precedence

Use UTF-8 JSON. The existing Python 3.9 helper can read it without dependencies (`README.md:5`). Resolve in this order.

1. **Built-in team.** With no files, use the complete example below in memory. Ordinary single-agent use needs no setup.
2. **Repository.** If present, `.taskboard/team.json` replaces the whole team. An omitted role stays absent. This file is local to the clone, shared by all worktrees and named boards, and excluded from Git (`README.md:47`, `skills/taskboard/taskboard.py:364`).
3. **Plan.** An optional `team-P-001.json` beside the selected `board.md` overrides individual fields for P-001. On board `web` that is `.taskboard/boards/web/team-P-001.json`. The operator can write this small override by hand. Setup writes only the repository file.

For example, after the API and UI owners agree on a response format, the operator can request two implementers for one plan.

```json
{"version": 1, "roles": {"implementer": {"default": 2}}}
```

Plan files require version 1 and a role map. Only existing role IDs and the fields `default`, `runtime`, `model`, `effort` and `escalation` are allowed. Replace each supplied field in full. Omitted fields inherit. An explicit `null` clears escalation. A plan cannot raise a maximum, grant write access or change label policy.

Plan IDs can repeat after `new`. Archive and remove the selected board's plan overrides on reset. Keep the repository file. Today `new` archives ordinary files but leaves most of them in place (`skills/taskboard/taskboard.py:1161`, `skills/taskboard/taskboard.py:1174`).

## Complete built-in team

```json
{
  "version": 1,
  "name": "Default team",
  "review_labels": {
    "approved": "ai-approved", "changes": "ai-request-changes",
    "agent_may_set_approved": false
  },
  "roles": {
    "coordinator": {
      "purpose": "Coordinator / integrator",
      "owns": "Own scope, task decomposition, dependencies, shared contracts, integration, progress reporting and final delivery.",
      "default": 1, "max": 1,
      "runtime": "codex", "model": "gpt-6.2-sol", "effort": "medium",
      "escalation": null, "access": "read-only",
      "prompt": "Be the single coordination owner. Add implementers only for independent slices with an agreed shared contract. Do not add a supervisor."
    },
    "implementer": {
      "purpose": "Implementer",
      "owns": "Own one bounded implementation slice, its tests and its review repairs.",
      "default": 1, "max": 2,
      "runtime": "codex", "model": "gpt-6.2-sol", "effort": "high",
      "escalation": {
        "runtime": "codex", "model": "gpt-6.3-astra", "effort": "high",
        "when": "Use for unusually difficult implementation, such as two failed attempts on the same case."
      },
      "access": "write",
      "prompt": "Read the slice and acceptance cases. Confirm the shared contract. Write the spec, run a failing test, then implement."
    },
    "tester": {
      "purpose": "Test / verification engineer",
      "owns": "Derive observable acceptance cases from requirements. Verify real boundaries, failures, cancellation, recovery and integration as applicable.",
      "default": 1, "max": 1,
      "runtime": "codex", "model": "gpt-6.2-sol", "effort": "high",
      "escalation": {
        "runtime": "codex", "model": "gpt-6.1-terra", "effort": "high",
        "when": "Use for browser, visual and computer-use checks."
      },
      "access": "read-only",
      "prompt": "Share cases before implementation. Report automated checks, actual runtime evidence and anything you could not exercise separately."
    },
    "reviewer": {
      "purpose": "Independent reviewer",
      "owns": "Inspect the implementation independently against requirements. Check correctness, maintainability and unnecessary complexity.",
      "default": 1, "max": 2,
      "review_command": "/theo-code-review <pr> post",
      "runtime": "codex", "model": "gpt-6.3-astra", "effort": "high",
      "escalation": null, "access": "read-only",
      "prompt": "Stay read-only. Trace connected behavior. Reproduce material findings. Send repairs to the responsible implementer. Recheck the final snapshot before clearing findings."
    },
    "consultant": {
      "purpose": "Consultant / challenger",
      "owns": "Advise when asked about ambiguous contracts, architecture tradeoffs, difficult diagnosis or disagreements.",
      "default": 0, "max": 1,
      "runtime": "codex", "model": "gpt-6.3-astra", "effort": "high",
      "escalation": null, "access": "read-only",
      "prompt": "Take one narrow question with concrete inputs and a required output. Recommend the smallest sound solution. Advice never replaces independent review."
    }
  }
}
```

### Schema rules

A repository file requires all four top-level keys and every field of each included role. Reject duplicate keys, unknown fields and versions other than integer `1`. Text fields must be nonblank strings.

- `review_labels` requires distinct label names `approved` and `changes` and a boolean `agent_may_set_approved`.
- Only the reviewer requires and accepts `review_command`, a command template containing `<pr>` for the PR number.
- Each key in `roles` is the role ID. Version 1 recognizes only the five IDs above. Require the coordinator. Other roles may be omitted. `purpose` names the job, `owns` defines its responsibilities and `prompt` is its opening instruction section, stored inline.
- `default` and `max` are integer counts per plan. The coordinator and tester use 1 of 1 when present. The on-demand consultant uses 0 of 1. Reviewers allow `default` 1 or 2 with `max` 2. Implementers require `1 <= default <= max`. A repository can raise the built-in implementer cap of 2.
- `runtime` names the CLI, `codex` or `claude`. A model is a single identifier without whitespace. Effort is `low`, `medium`, `high` or `xhigh`. Escalation is null or a complete alternate runtime, model, effort and plain English trigger. The helper treats these values as data.
- `access` governs source edits. Use `write` for implementers and `read-only` for everyone else. Read-only agents can still update the board and publish their assigned reports under repository rules. Settings grant no additional permissions.

## Interactive setup

Ship `setup-team` as a sibling skill in the existing Claude Code plugin, like `taskboard:retro` (`.claude-plugin/plugin.json:2`, `.claude-plugin/marketplace.json:9`, `README.md:90`). The skill asks questions. The helper validates, renders and saves the file.

Use Claude Code's `AskUserQuestion`. Each call contains at most four questions. Each question has a header of at most 12 characters and two to four options. The client adds **Other** for free text. Only Roles uses `multiSelect: true`. Brackets below show headers. Vertical bars separate option labels.

### Default path

```text
Call 1
[Team] Which team should this repository use?
  Default team | Customize | Cancel

Default team -> show the path and complete JSON above.

Final call for a new file
[Save] Write this team to .taskboard/team.json?
  Write file | Customize | Cancel

Final call for an existing file, after showing the diff
[Replace] Overwrite .taskboard/team.json with the file shown?
  Overwrite | Customize | Cancel
```

### Customize

Keep the coordinator and selected roles in built-in order. Substitute each role ID for `<role>`. Include only the Count question that applies to that role.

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

One call per role
[Model] Which CLI and model should <role> use?
  codex/gpt-6.2-sol | codex/gpt-6.3-astra | codex/gpt-6.1-terra | claude/sonnet
[Effort] What reasoning effort should <role> use?
  Medium | High | Low | Xhigh
[Count] How many implementers should start when independent slices are ready?
  1 | 2
[Count] How many reviewers should independently review each head?
  1 | 2
```

Approved and Changes name the labels in `review_labels`. Approval sets `agent_may_set_approved`. Count sets `default`. Split Model at the first slash. Lowercase Effort. Inherit other fields, including `review_command`, from the built-in team. Show the file and use the same final call.

For **Other**, trim whitespace. Accept a label name, valid CLI/model pair such as `claude/opus`, supported effort, count within the cap or comma-separated list of known optional role IDs. Combine role IDs with checked options and remove duplicates. Explain invalid values and repeat just that question. Team and Approval accept only listed choices. Free text never authorizes a write.

Validate before preview. Show the complete UTF-8 file including its final newline. For an existing file also show a unified diff. Identical bytes mean no change. Only the matching **Write file** or **Overwrite** button saves. Under the root board lock, recheck the target. If unchanged, atomically write the preview bytes. Otherwise release the lock, refresh the preview and ask again. **Customize** restarts customization. Cancellation, dismissal or lost interaction leaves the file untouched.

Without interaction or `AskUserQuestion`, print the effective repository team, falling back to the built-in team if absent. Write nothing. An invalid existing file is an error, never a reason to silently use defaults.

## Starting a team

Add one read operation to the helper. `tb` below means `python3 .taskboard/tb`. The operator or coordinator reads the full team. Each agent reads its own settings from the same board and plan.

```text
tb team --plan P-001

PLAN=P-001 ROLE=implementer SLOT=2 OWNER=P-001-implementer-2 SLICE=TB-0007
Read AGENTS.md and the taskboard skill. Use --owner P-001-implementer-2 on every command.
Run tb --owner P-001-implementer-2 team --plan P-001 --role implementer --slot 2.
Read the plan and slice with show. Follow your role section.
```

Use `<plan>-<role>-<slot>` even for one agent, for example `P-001-coordinator-1` or `P-001-reviewer-1`. Slots run from 1 through `max`. On a named board include its selector, such as `--board web`, before every command. The role view returns the expected owner, role fields and label policy. Read `purpose`, `owns` and `prompt` with the task and repository rules.

The coordinator plans from `default`, assigns distinct slots up to `max` and records shared contracts with `note`. Give each writer a separate worktree. If the trigger in `escalation.when` applies, the coordinator notes the reason and alternate settings on the task. Continue under the same owner and slot. Before acting, the agent checks its owner, CLI, model and effort against the base assignment or recorded escalation. Stop on a mismatch. The helper neither counts live processes nor switches models.

Validate both layers before returning settings. Refuse an unknown plan, absent role, invalid slot, excessive count or missing model with exit 1 and the offending path and field. Never claim on a failed lookup. Leave ordinary board commands and arbitrary owner labels unchanged.

For the example above, check that TB-0007 belongs to P-001, then run `tb --owner P-001-implementer-2 claim TB-0007`. Keep that owner on every board action, even after moving worktrees. Explicit owners override inherited identity. Claims still check dependencies and the separate WIP limit of two doing or waiting tasks per owner (`skills/taskboard/taskboard.py:378`, `skills/taskboard/taskboard.py:1005`, `skills/taskboard/taskboard.py:1239`).

Only the claimant changes task state. Peers append facts and links with `note` (`skills/taskboard/taskboard.py:971`, `skills/taskboard/taskboard.py:1045`). This keeps evidence available to the read-only retro (`skills/retro/SKILL.md:8`). The implementer sets `awaiting review` while peers check the PR. Only after the coordinator verifies readiness does the claimant set `awaiting owner: merge #42`. The owner in a gate is human (`skills/taskboard/SKILL.md:49`, `AGENTS.md:5`).

## Evidence on the PR

Reviewers and testers send repairs to the implementer and note the PR, full head SHA, result and comment link on the task. The coordinator checks the latest report per owner on the current head. Every assigned reviewer must clear it and the tester, if assigned, must report a pass. A new commit invalidates all reports. Omitting a role never waives a repository requirement (`examples/implementer-group.md:199`).

### Independent review

Each reviewer checks every head independently of the author and other reviewers. Substitute the PR number for `<pr>` in `review_command`. Every command must post a GitHub `COMMENT` review on that head with a verdict, blockers with `path:line` and reproduction evidence, and separate nonblocking notes. End with a hidden marker giving the actual owner (`P-001-reviewer-1` or `P-001-reviewer-2`), model, effort and full SHA.

```text
Verdict: request-changes
<!-- team-review reviewer=P-001-reviewer-1 model=gpt-6.3-astra/high head=<full-sha> -->
```

Require the marker head and the review's `commit_id` to equal the live PR head. A shared GitHub account or label alone proves nothing. Recheck every prior blocker on the final head. Only `approve` or `approve-with-notes` with zero open blockers clears review. Never edit the branch, push, submit a GitHub approval or merge.

Use the names in `review_labels`. On blockers, add `changes` and remove `approved`. With the built-in `agent_may_set_approved: false`, a clean review changes no labels.

Where agents may apply the approval label, set `agent_may_set_approved` to `true` in `.taskboard/team.json`. Then add `approved` and remove `changes` once all reviewers clear the head. Use `true` here, create missing labels and keep exactly one of `ai-approved` and `ai-request-changes` (`AGENTS.md:7`). Repository rules always win.

### Verification

Before implementation the tester posts acceptance cases on the task. For example, given an upload cancelled midway, when the user retries, then exactly one object should exist. For each requested head post one PR comment with this first line and all three sections.

```text
VERIFICATION tester=P-001-tester-1 head=<full-sha> result=fail
Automated checks
  upload_retry passed in CI <run-url>.
Runtime evidence
  Cancelled a live upload in staging. Retry created two objects.
Not exercised
  Browser recovery after reload. Staging browser unavailable.
```

Include commands, observed outcomes and links where available. Write `none` for an empty section. Use `result=pass` only when all required cases pass and no material gap remains. Explain every unexercised case. Recheck after repairs.

## Behaviors to test later

- With no files, return the five roles above without creating settings. Reject duplicate roles, unknown versions, blank models and a second coordinator.
- A plan can select two implementers while inheriting their model. Refuse three against a cap of two. Isolate identical plan IDs on sibling boards and discard overrides on reset.
- Reject an omitted role or slot zero before a claim. A model switch preserves the owner and WIP count.
- Keep every question batch within the tool limits. Retry invalid Other input. Save exactly the confirmed bytes. Refuse stale overwrites. Cancel and non-interactive preview never write.
- Start one reviewer by default. Allow two, reject three. Require both slots' latest reviews to clear each head. Two reviews from one slot cannot suffice.
- Try a custom command. Require a `COMMENT` with verdict, located blockers and marker. Reject mismatched heads and stale verification.
- Try custom label names. Blockers add `changes` and remove `approved` under either policy. All clear leaves labels untouched by default and reverses them with permission.

## Alternatives considered

- **Keep the env file.** Every plan still needs a launcher and a second task list.
- **Track settings in each branch.** Two worktrees on the same board could resolve different teams.

## Open questions

- Do operators need to share a team across clones through Git?
- Should setup also offer to write a plan override?

## Out of scope

No new marketplace, scheduler, polling loop, runtime launcher or permission system. Operators keep their current clients. Taskboard supplies instructions and validates settings. It never merges.
