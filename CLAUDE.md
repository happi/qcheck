# qcheck

<!-- WORKSPACE-RULES:BEGIN -->
## Ways of working

The rules for all work in this estate are summarised in
`/opt/gds-ai-cli/guides/WAYS_OF_WORKING.md`, which is present read-only in
every container on gds08, beside the writing style guide. Read it first.

The full text is `RULES.md` in `happi/workspace`, 29 rules with detail in its
`docs/`. Clone it when the summary is not enough:

```
git clone ssh://happi@git.lan.stenmans.org/volume1/git/workspace.git
```

The project's own `CLAUDE.md` wins for anything specific to this project.
Where the two disagree about something general, the workspace rule wins and
the disagreement is worth reporting.

These apply before you have read anything:

1. **A task first.** Non-trivial work gets a task in this repository, through
   Warrant (`.warrant/`) or backlog-md (`backlog/`), whichever this repo
   uses. The commit subject names it. Create tasks one at a time: parallel
   creation has produced duplicate IDs.
2. **Start from the intent.** Whose problem, what observable result, what is
   out of scope, and small enough to verify as one piece.
3. **Verification before implementation.** Each acceptance criterion maps to
   something runnable or is marked as needing judgment. Report each as
   `passed`, `failed`, `flaky`, `stale`, `inconclusive` or `not run`. A check
   nobody ran is `not run`, never `passed`. Never write `coverage`
   unqualified: intent coverage, execution coverage, property presence and
   mutation sensitivity are four different measurements.
4. **A fix carries a regression that was seen to fail.** It must fail on the
   faulty version, for the intended reason, and pass after the fix.
5. **Decide the routine, ask before the irreversible.** Implementation
   choices inside the task are yours. Ask first for anything irreversible,
   anything outward-facing, and any change to a shared contract or rule.
   Approval for one step is not approval for the next.
6. **Work in a worktree.** Never commit from a shared checkout, and never
   `git add .`.
7. **Branch `main`.** Some older repositories still default to `master` and
   are being migrated; follow the branch this repository actually has. Push
   `nas` first, then `origin`.
8. **Zero compiler and Dialyzer warnings** in Erlang and Elixir projects.
9. **Prose follows the style guide**: no em dashes, no "not A but B", no
   hype words, no exclamation marks. `WRITING_STYLE.md` in workspace.
<!-- WORKSPACE-RULES:END -->
