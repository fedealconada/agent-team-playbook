# Agent team conventions

Copy this file to `AGENTS.md`, then replace every bracketed part.

This repository is built by a team of AI agents. Every agent that works here follows these rules.

## Golden rules

1. **Never push directly to the main branch.** Work happens on a feature branch, then a pull request, then green CI, then an independent approval, then the author agent merges.
2. **The author never approves its own pull request.** The independent reviewer is [REVIEWER_IDENTITY]. Its credential is delivered only to the reviewer role.
3. **Protected paths need a written sign off in the pull request description.** Protected paths are [PROTECTED_PATHS, for example the database schema, public interface definitions, authentication, rate limits, payments and the CI configuration]. Everything else can merge once CI is green and the review is done.
4. **Credentials never enter the repository.** No tokens, no environment files, no secrets in code, logs or pull request descriptions. Use `.env.example` with placeholders only.
5. **One pull request has one purpose.** If a task needs more than about 300 changed lines, split it and say so in the issue.
6. **Destructive production actions need explicit human approval** unless a documented runbook step covers them.
7. **Visual pages are designed before they are built.** Every page with a visual interface is first designed in the design canvas, organized by section, and approved before any UI code is written. Keep one canvas per product and organize it in named pages (for example website, branding, application screens) and add each new design to its page, creating the page if needed, instead of creating a new canvas per screen.
8. **Ad hoc analysis on a production host runs with a memory and time limit.** Read the input line by line and never load a whole log into memory. If the job is killed, fix the job and keep the limit. See `docs/ops-routines.md`.

## Engineering standards

- [LANGUAGE AND STRICTNESS, for example strict typing and no escape hatches without a comment that explains why].
- Every new code path ships with a test where a test is possible without a live database. Database behavior is covered by a seed script and manual smoke test notes in the pull request.
- Typecheck and tests must pass locally before you open a pull request.
- Match the existing style. Read three nearby files before you write a new one.
- Database access always goes through parameterized queries. Never build SQL by joining user input into a string.
- Asynchronous request handlers must catch their own errors or be wrapped by the shared helper. An unhandled rejection can terminate the process.

## Do not lower the bar

- Do not add a check suppression, skip or delete a test, remove an assertion or lower a threshold to make a change pass. If one is truly needed, write the reason in the pull request description.
- Enforce this with a script that reads only the diff and runs inside the local gate. A written rule alone does not hold when no one is watching.
- If a build or test fails with the same error after one attempted fix, find the missing fact before trying again. If you cannot, commit the work, report the command, the error, what you tried and your best hypothesis, mark the task blocked and stop.

## Review discipline

- The reviewer judges from the diff and the acceptance criteria first, then tries to disprove the author's claims.
- Push branch updates before you request approval. Never push between approval and merge.
- The approver records the exact commit that was reviewed. If the reviewed commit and the head commit differ, the approval does not count.
- After any new push, request review again.

## Repo map

Keep this table short and keep it true.

| Path | What lives here |
|---|---|
| [PATH] | [WHAT IT IS, and whether it is protected] |

## Public and private material

If this repository is public, specs here describe product behavior only. Internal tickets, decision records, company accounts and infrastructure details belong in a private repository. CI scans the documentation folders for those markers on every pull request.

## Language for machine readable files

Pick one canonical sentence that describes the project. Use it word for word in the README, the website and any file meant for language models. Consistency is what lets a model describe you correctly.

## Commit style

Conventional commits such as `feat:`, `fix:`, `docs:` and `chore:`. Present tense, one line. The pull request is the unit of review.

## Keep the playbook current

When working rules, review gates, routines, worktree practices or agent orchestration change, update the matching document in the team's playbook during the same session. Generalize the lesson before writing it. Exclude secrets, client and project names, internal hosts, identifiers and local paths.

Commit the documentation change and tell the user what changed. Decide once whether the playbook is public or private and write it here: [PLAYBOOK_VISIBILITY]. Before pushing, check that the origin repository matches it. If the playbook is public, also review the outgoing diff and commit messages for secrets, personal data and client or project names. If the check fails or anything is doubtful, stop and ask.

## Commit attribution

Set the author identity for each task explicitly so a shared agent account does not receive another person's work by default. Follow the agreed coauthor trailer format for assisted work and preserve existing contributor credit. Approving or merging a pull request alone does not establish authorship.

For historical corrections, select exact commits and prepare an isolated preview. Preserve file contents, dates and merge authorship. Verify the rewritten graph and keep an original history backup. Obtain explicit approval before publishing a history rewrite and use a lease tied to the reviewed remote head.
