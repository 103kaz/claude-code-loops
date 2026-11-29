# Changelog

## 0.3.8

- When the project has no `.claude/verify.sh`, the pre-push hook's block message says so and names `/code-guard:setup-verify` (or `/code-loops:init-verify` without code-guard). With the file present the message is unchanged.
- The review loop's report starts with a verification status line ("done", "not done" with the skill that creates `.claude/verify.sh`, or "left to code-guard"), so a skipped verification is no longer only a detail further down.

## 0.3.7

- The pre-push hook section of the README is shorter; the rules for the grace after a block are in the comment at the top of `hooks/pre-push-review.sh`. No behaviour change.

## 0.3.6

- The README ("With code-guard") says that when the effective `disableAllHooks` value is true, code-guard's verify loop does not run and the review loop's report does not notice. No behaviour change.

## 0.3.5

- Without `CLAUDE_PLUGIN_DATA`, the pre-push hook keeps its record under `$CLAUDE_CONFIG_DIR/plugins/data/code-loops` (or `~/.claude/...` when `CLAUDE_CONFIG_DIR` is not set) instead of always under `~/.claude`.
- After a block, the commits that add the review loop's fixes on top of the blocked HEAD go through on the same push from the same branch, once the transcript of the session that was blocked shows the review loop was run since the block. Before, each new commit was blocked again, so committing the fixes meant another review. This works once per block; a HEAD that does not descend from the blocked one, a different push, another branch or session, a session without a readable transcript, or a blocked HEAD that a remote-tracking ref already has asks again. The added commits are not checked, and the grace has no time limit until it is used.

## 0.3.4

- The install command adds the marketplace over its https URL instead of the `103kaz/claude-code-loops` shorthand, which clones over SSH when a key is configured. No behaviour change.

## 0.3.3

- The README is split into "Using it alone" and "With code-guard", and the pre-push hook section is a list.
- New plugin option `pre_push_review` (default on). Set it to false to turn the pre-push hook off without disabling the plugin, for a project or a user whose own rule already asks for the review before a push. The skills are not affected.

## 0.3.2

- The pre-push hook judges every `git push` on the command line, not only the first (`git push --dry-run ...; git push ...` was let through).
- The hook records the push words with the HEAD, so a different push of the same commit (for example one that code-guard blocked first) still asks for the review.
- The hook reads `cd ~/dir` and a `git -C` that belongs to the push itself, not one of another git command on the line. A `cd` that cannot be followed (`cd -P x`, `cd "$DIR"`, a missing directory, a subshell) no longer moves the directory the push is judged in.
- Several pushes on one line are recorded together, so one retry of the line goes through. The record is made from the whole command, so pushes that differ only inside quotes ask separately.
- The retry of a blocked push goes through only after the session transcript shows `/code-loops:review-loop` was run since the block (the Skill tool call or the user's slash command, not the text of a command or of a file); otherwise it is blocked again. A retry from another session reads that session's whole transcript. Without a readable transcript, or one in an unknown format, it behaves as before.
- A `-C` directory that holds spaces or the word `push` is read as one word; the redirection target in `git push --tags origin > out.log` is not counted as an argument. When one line holds several pushes, each block message is shown.
- Redirections (`2>&1`, `>/dev/null`) are no longer counted as arguments of the push (`git push --tags origin 2>&1` is a tags-only push). Several `-C` options and a quoted `-c` value before `push` are read, so the hook judges the repository git acts on.
- `/code-loops:review-loop` no longer reports verification as done when code-guard does the verifying: code-guard runs only after a turn that changed files and only for an approved `.claude/verify.sh`.

## 0.3.1

- With code-guard enabled, `/code-loops:review-loop` no longer runs `.claude/verify.sh` itself and leaves it to code-guard's verify loop, which runs only an approved script. `/code-loops:init-verify` points to `/code-guard:setup-verify`.

## 0.3.0

- A PreToolUse hook blocks the first `git push` from Claude for each HEAD commit and asks Claude to run `/code-loops:review-loop` first. The retry of the same HEAD goes through; a new commit asks again.

## 0.2.0

- `/code-loops:review-loop` asks at the end whether to run an independent review of the diff (a subagent that reads only the diff). It uses `.claude/review/checklist.md` when the project has one.

## 0.1.0

- First version: `/code-loops:review-loop`, `/code-loops:doc-code-consistency` and `/code-loops:init-verify`.
