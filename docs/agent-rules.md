# Agent rules

How Claude and other coding agents work in this project.

## Precedence

1. The user's instructions in the current session.
2. This repo's `CLAUDE.md`.
3. This page.
4. Claude's own memory notes.

When two sources disagree, follow the higher one and tell the user, so the lower one gets fixed.

## Writing

* Never use `;`, `--`, an em dash or a standalone `-` as punctuation in anything written for the user: chat, commit messages, PR text and these docs. Split the sentence, or use a comma, or a colon before a list. Hyphens inside words and identifiers are fine, and so is anything in quoted code.
* Keep public posts such as PR comments and issue reports short: one line of context, the evidence, one paragraph of interpretation.

## Docs content

* Pages in `./docs` hold generalized knowledge anyone could use. No absolute or home paths, scratch directories, machine hostnames or IPs, or where files and backups are stored. Those go in Claude's memory notes.
* Allowed: repo-relative paths, make targets, public URLs, hashes, commit ids and versions.

## Code and git

* No comments by default. One line when the reason is not obvious, two only when truly required. Anything longer belongs in the commit message.
* No cosmetic changes such as renames, reformatting or tidy ups. When a task touches many lines, state the line count first.
* No Claude attribution and no `Co-Authored-By` trailer.
* Leave changes staged. Do not commit, push or open a PR unless asked.
* Write the least code that does the job, in the style of the file touched. No speculative or single-use helpers.
* Control flow is sequential plain `if` blocks with named booleans. No switch dispatchers, no else-if chains and no packed conditions.

## Safety and approvals

* Treat devices and shared services as production. Confirm before any delete, wipe, force push or destructive command, even inside an approved task.
* Approval covers exactly the action approved.
* Read and understand anything before overwriting or deleting it.
* Never print a decrypted secret into chat, logs or files.
* Do not install anything on the host unless the user asks. Use a container or, for Python, a virtual environment. If a host install cannot be avoided, ask first and name exactly what and why.
* Document every container image or virtual environment the project uses in `./docs`, with its purpose and how to recreate it.

## Debugging

* Once the user confirms hardware works under known good software, the hardware is good and the bug is in our code.
* No conclusions from silence. Say "the log does not show X", name what would tell the cases apart, then measure it.
* Measure in the active state, with the workload running.
* One hypothesis per reset or manual step. Batch every useful probe into each run and report what each ruled in or out.
* Compare against a known good reference instead of guessing.
* Stay on the one issue. Note side findings for the user rather than chasing them.

## Long running work

* No foreground polling loops. Start a background script that exits on the event and let its notification wake the session.
* Never use `pkill -f` or `pgrep -f`. Stop processes by PID file or task ID.
* When the usage hook reports session usage at or above 100%, stop at a safe point and summarise.
