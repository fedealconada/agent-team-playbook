# Review by phase: when to drop pre-merge review

The independent reviewer pattern pays for itself once a mistake can hurt real users or move real money. Before that, it can cost more than it protects. This document records why one team switched pre-merge review off during its MVP phase, what it kept, and how it plans to switch it back on.

## What went wrong with review in the MVP phase

- **The human lane starved.** Changes that needed a person to approve them produced approval cards faster than two founders could decide them. Over two days, more than two hundred cards were created and none was decided.
- **Approvals died before anyone used them.** Branch protection required branches to be up to date with main, dismissed approvals on every push, and the merge gate pinned each approval to an exact commit. Every merge to main therefore voided every other pending approval. One finished change lost its approval three times in a single day while it waited to merge.
- **Agents spent their time on process.** Re-approval sweeps, update merges, escalations and the rules that governed them grew into a large share of the work, and finished changes still sat for days.

None of this was a reviewer failing to find bugs. The cost was latency and churn.

## The decision

While the product has no users, no change waits for a review in any tier. A pull request merges as soon as its required automated checks pass. The author merges it, or arms auto merge.

What stays:

- **Automated checks block every merge.** Tests, typecheck and build, a secret scan, and on a public repository the checks that keep private paths and internal markers out. Never weaken a check to get a merge through.
- **Every change still goes through a pull request.** Nobody pushes to main. On a private repository without branch protection, the deploy job refuses any commit that is not the merge commit of a merged pull request, so a direct push never reaches production.
- **A weekly audit replaces review.** Once a week a security agent reads every change merged during the previous seven days and lands fixes or reverts directly. It alerts the founders only for a serious finding, such as a security hole, data loss, a leaked secret or money moving wrongly. It sends no routine report.
- **Destructive production actions still need a person** when they fall outside a documented runbook.

What goes: required approvals, the approval coverage check, merge order freezes, the review stall detector, approval cards, re-approval sweeps, and the rule that a branch must be up to date with main. Dropping that last rule ends the update merge loop without needing a merge queue. A merge queue would also run the full suite once more per change, which a single self hosted runner cannot afford.

## Write the trigger to switch back

Record in the decision itself when review comes back: the first real users, or the first real money flowing through the product. Keep the old gate documents on record instead of deleting them. Restoring review should mean reverting the change that removed the gates and restoring a saved copy of the branch rules. Save that copy before you change the rules.

The risk is explicit. Merged code still runs on a production server with elevated privileges, so after this change whatever an agent merges runs there without anyone reading it first. Accept that only while the blast radius is small.

## What to change when the product goes to production

Do not switch everything back at once. Tie each change to a trigger and write the triggers into the decision.

**At the first real users:**

1. **Give every agent its own identity.** If agents push with a person's account, the git host cannot tell them apart, and every rule that says only a person may do something, such as bypass or approve, rests on the agents obeying a text. Each agent gets its own account with the narrowest token that works, and each person keeps a separate account.
2. **Deploy to staging first.** Every merge lands on staging, a smoke test runs there, and only then does production update. Keep a rollback that takes one command and that you have actually run, not only written down.
3. **Make database migrations reversible.** Expand first and contract in a later release, so a rollback never meets a schema it cannot read. Take a backup and verify it before any migration runs in production.
4. **Run CI on more than one machine.** Add a second runner or pay for hosted minutes. An urgent fix must never wait behind a saturated queue.
5. **Alert in minutes, not in a weekly audit.** Errors, downtime and failed payments page someone. Write down who decides to revert and how users hear about an incident. The weekly audit becomes a second line, not the first.

**At the first real money or sensitive personal data:**

1. **Bring back review where a mistake cannot be undone.** Route by risk tier, computed from the diff alone. Documentation, tests and style need no review. Normal code gets an independent agent reviewer plus a random post merge audit. Payments, authentication, personal data, migrations and CI itself need an independent review before merge. Reverting a week later does not refund a wrong charge or recall leaked data.
2. **Close the fast path.** Main must be green before every merge, for people too. Fund the CI capacity that made the fast path tempting instead.
3. **Add a merge queue once several pull requests land per hour,** so changes that are each green alone cannot break main together.
4. **Have the weekly audit report to a person.** A short summary that someone reads every week, not only alerts for serious findings.

The old gate documents are the starting point for this step. That is why the MVP decision keeps them on record instead of deleting them.

## Wake the agents only for events that need an owner

The team had replaced polling with webhooks that wake the right agent when something happens on a pull request. With no review, only one event still needs an owner: the checks on a pull request finished green, so somebody should merge it. Filter the webhook relay down to that event. Review requests, pushes and other check results then stop waking anyone, which cuts orchestrator runs and runner load. A failed check wakes nobody, because the author sees it on its own pull request.

Each orchestrator run usually leaves a record behind, such as an issue. If the relay fires on every event, the board fills with run records that did nothing.

## A fast path for humans

When the founders work directly with a coding agent in their own sessions, waiting for a busy shared runner is pure waste. They get a fast path:

1. **One script runs the pull request checks locally.** It mirrors the CI configuration, including its changed path gate, so a change that only touches the web app does not run the deploy harnesses. The secret scan and the private path checks always run.
2. **A pre push hook runs that script, but only in clones that opted in.** An install script sets the hooks path and a git config flag. The hook does nothing unless the flag is set, so agent clones are untouched.
3. **The founders may merge right after the local checks pass.** They still open a pull request and merge it at once. That costs seconds and keeps history and the deploy link intact.
4. **CI still runs on main after the merge.** If it goes red, fix or revert immediately.
5. **Their pull requests do not use the shared runner.** A branch name prefix, for example `local/`, makes every pull request job skip. A skipped job never reaches the runner. Prefer the branch name to a label. A label arrives after the pull request opens, so the jobs are already queued, and a run started by an unrelated label can hide a failed check.

The checks that the local script leaves out, such as browser tests, then run for the first time on main, at the same time as the deploy. Run them locally when the change touches a screen.

On a repository with branch rules, required checks usually count only when the CI integration reports them. Checks run on a laptop do not count, so the founders need a bypass on the rules. If the agents push with one of the founders' accounts, the host cannot tell the founder from the agents. The bypass then rests on a written rule, agents never use it, and not on a mechanism. Say so in the rules file.

## A single runner is a single point of failure

Moving every job to one self hosted machine removes the bill for hosted minutes, but every queue now waits on that machine. A database timeout under load fails a check that has nothing to do with the change. Plan a second runner or a fallback before the team grows.

Do not let finished work hold the queue. When a pull request closes, its waiting runs are useless, so cancel them. A workflow that also starts on the closed event, joins the same concurrency group and skips all its jobs does this without using the runner. Key the group by pull request number. After a merge the ref of that event can be the main branch, and a group keyed by ref would then cancel the runs of main.
