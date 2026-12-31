# AGENTS.md — TcpTools

Rules for AI agents working in this repository.

## Issues: tracked in DYNATEC Project

This repository's issues — bugs, features, improvements, tasks and questions — are kept in **DYNATEC Project's issue tracker**, not in
GitHub issues, TODO files or final reports: **TcpTools** (product key `TCPTOOLS`). People see them at `https://portal.dynatec.no/project#/products/TCPTOOLS`; an issue's key
looks like `TCPTOOLS-12`.

Use Portal MCP application_tools to read each needed schema first, then call_application_tool (DynatecProject). If the page is required, ask the user to open https://portal.dynatec.no/project and retry. Use get_item/update_item for details and progress, add_git_link for Git links, list_products/add_product_area for areas and plan_product_release/product_release_notes for releases.

All suite work, including investigations, small fixes, tests, tooling, dependencies and deployments, needs an issue before starting. Find or create one per affected product and cross-link them in comments. No commit, release or deploy without one. Log progress, verification, commits, releases and deployments in issue comments as you go.

**Rules.**
1. **Look first, then work.** Before ANY change, find its issue (`find_product_issues`); when there is none, create one — every piece of work has one, however small.
2. **Report what you find and do not fix** — bugs, gaps, follow-ups, "left" items of a report — as issues (one issue per problem, a clear title,
   what happens, what should happen, how to reproduce, the version or commit). Do not leave them only in a chat or a final report.
3. **Name the key** in commit messages, branch names and pull request titles (`TCPTOOLS-12: …`): the tracker's GitHub webhook links them by itself.
4. **Move the issue** as the work moves: InProgress when you start, InReview when it waits for review or release, a comment saying what was done
   and where (commit, release). Done is set when the work is in a release; nothing is ever deleted (WontFix or Duplicate instead).
5. **Never** put secrets, tokens, passwords, customer personal data or production connection strings in an issue or a comment.
6. Severity: Critical (data loss, security, production down), Major (a main function broken, no workaround), Minor (default), Trivial (cosmetic).
   Write in English; the person may write in Norwegian.

## When the work is finished

Do this without asking, unless the user has said otherwise:

1. **Check.** Run this repository's checks. Only finished work with green checks goes on to the next steps.
2. **Commit, merge and push.** Commit all of the work, bring in the newest `origin/master`, merge to `master` and push. Where CI runs, read its
   conclusion: a run that has ended is not always a run that passed.
3. **Release** the way this repository releases. If it has no releases, the push is the last step. A rule in this file that a deploy or a
   release must be asked for still applies.
4. **Clean up what you made.** Delete temporary files, logs, builds and test data, stop the processes you started, and remove your worktrees
   and your merged branches, also on `origin`. Remove links in a worktree (such as `node_modules`) before the worktree itself, or the
   delete can follow them into the main checkout.
5. **Leave what others made.** Another session's worktree, branch, uncommitted files or processes are not yours to remove.

Then say what was released, and what is left, if anything.

## Efficient agent work

Use the lightest capable model (GPT-6 Luna, Claude Haiku, Gemini Flash) for routine files, tracker updates and checks. Delegate independent batches when supported and cheaper, with minimal context. Do tiny tasks directly. Reserve complex work and final review for GPT-6.3 Astra, Claude Opus or Gemini Pro. Use available equivalents or continue locally. Search first, read relevant sections, reuse issue keys and summarize logs. Keep every required read, registration, progress update, test, push, CI check, approval and release.
