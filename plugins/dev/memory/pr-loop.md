---
kind: knowledge
when-and-why-to-read: When a branch is ready to become or update a pull request, this knowledge should be read because it keeps the branch reviewable, current with its target, and safely watched until CI and review work settle.
short-form: Prepare an owned branch, rebase it linearly, prove repository CI parity, open a reviewer-facing PR, watch it until ready, and merge only when repository or user policy grants approval.
slash: true
surfaces:
  - on: boot
    at: name
  - on: memory-read
    match: git/pr-loop
    at: content
---

# /dev:pr-loop — prepare and watch a pull request

Carry the current change through a review-ready pull request. Treat arguments as constraints such as the target, issue, or requested scope. Inspect the repository's contribution guidance, PR template, CI workflows, configured remotes, and available provider tooling before choosing commands. Repository policy supplies provider, title, body, approval, and target-branch details; this command supplies the portable loop.

## 1. Establish ownership and the target

Inspect the current branch, worktree, index, working tree, upstream, and existing PR. Work only in a checkout deliberately owned for this PR. Before any rebase, reset, checkout, or commit, identify every modified path and its owner. Keep unrelated, unknown, or another worker's changes out of this PR. If the checkout is shared, its ownership is unclear, or independent fixes will run concurrently, create or move to an isolated managed worktree before changing history.

Commit only named paths that belong to this PR, and only after their relevant verification passes. Never stage all changes by default, and never absorb dirty work merely to make a branch clean. Preserve unowned work where it is, or ask its owner or the user how to separate it.

Choose the target in this order: an explicit user instruction, repository guidance, then the repository's normal integration branch discovered from its configuration and recent accepted changes. Ask the user if that evidence conflicts or does not select one branch. Record the target, source branch, PR URL or number when one exists, and both watcher identities in `$CRTR_CONTEXT_DIR` so a later wake can resume the same loop.

## 2. Integrate linearly and prove parity

Fetch the selected target and rebase the owned PR branch onto its remote tip. Do not merge the target into the branch. Rebase first and build on the rebased tip: a fix, version bump, or regenerated lockfile committed onto a stale base has to be redone, and its verification proves nothing about the base the PR will actually merge from. Inspect upstream commits before resolving a real conflict; preserve work that is still required, and ask the user when two legitimate behaviors conflict. An empty replay can mean the same patch already reached the target: confirm that equivalence, then drop that replay rather than recreating it.

Push a rewritten branch only when it is the isolated PR branch and the remote lease still identifies the expected history; use a lease-protected force push, never an unrestricted force push. Otherwise stop and reconcile branch ownership. One push carrying the rebase and the new commits together is correct; do not push twice.

Derive local CI parity from the repository's checked-in workflows and their referenced scripts, manifests, and configuration. Run the applicable build, lint, type, test, generated-file, and other required gates in the same environment or closest documented equivalent. Fix failures in owned paths, rerun the affected gates, then commit and push only those verified paths. Do not invent a generic command set or claim a green gate that was not run.

A gate that cannot run locally for want of a credential, service, or platform is unverified, not failed. Say which gate it was and why, and let CI run it. Before concluding a dependency or artifact is missing because a local fetch failed, check whether the same fetch fails for a version already known to be in use; when it does, the credential is the fault and the artifact's existence must be established from the publishing job's own output instead.

## 3. Open or update the PR

Use the repository's configured PR provider and current tooling to find an existing PR for the branch or create one against the selected target. Write the title and body through [[dev/pr-description]], then apply the repository's conventions and template. Keep the body specific to this diff; do not copy personal communication rules or project policy into this portable workflow.

Capture the provider identity and read the PR's current checks, reviews, and comments before arming a watch. Handle a current settled failure or actionable review item immediately; a watcher baseline cannot discover facts that existed before it was armed.

## 4. Watch through the runtime

If the runtime offers a PR watch (for GitHub, `crtr github watch-pr <pr url>`, and `crtr github watch-run <run url>` for one workflow run), use it and skip the watchers below: CI results, reviews, comments, the merge and post-merge CI arrive in your inbox. Otherwise, watching is polling with change detection. Cron cadence bottoms out at 60s, which is the true floor on how fast a failure can reach you; never claim or design for instant notice, and never hold a terminal open to poll faster.

Build one stable, sorted PR-state summary from the provider API or CLI: PR state plus an explicit merge outcome derived from the provider's merge field or timestamp, so a merged PR prints `merged` rather than merely `closed`; whether every check is terminal; whether every check is terminal AND passing, as its own field, so the moment the PR goes green is itself a change; every non-success terminal check; and non-pending review or comment activity with stable identifiers. Treat running or pending checks as pending, never as failures, and never emit an empty conclusion as a failure. Sort every collection so ordering alone cannot produce an event.

On GitHub, `CheckRun` uses `status` and `conclusion`, while `StatusContext` uses `state` and identifies the check with `context` instead of `name`. A missing `status` does not mean completion, and `PENDING` is never a failure. Cross-check any red classification with `gh pr checks` before reporting a failure.

Emit aggregates, not per-check status. A summary listing each job's state changes on every single job completion and wakes you dozens of times per run for nothing; a boolean plus the terminal failures wakes you only when a decision is actually available.

Arm two watchers, both with a `node:$CRTR_NODE_ID` sink, `--anchor-self`, and a dynamic name carrying the repository and PR identity:

- **Events**, at the 60s floor with `--on-output on-change` and `--tier urgent`. It prints the stable summary and nothing else, so it delivers exactly when something changed: the first terminal failure, the flip to all-passed, a new review or comment, a merge or close, or a mergeability change. Urgent so it steers you mid-turn or wakes you from dormancy.
- **Status**, at a slower cadence with `--on-output always` and `--tier normal`. It prints a one-line human-legible roll-up — state, head, mergeability, passed/failed/pending counts, any failing names, review and comment counts — so a periodic heartbeat arrives even when nothing changed. Normal so it waits for a running turn to settle rather than interrupting it. Bound it with `--expires`, because an `always` watcher on a node sink revives the node every cadence for as long as it lives, and a forgotten row is then an unbounded wake loop.

Do not use a fixed node ID, checkout path, cron name, or sink. After arming, end the turn rather than polling or holding a terminal open. Keep both watchers until the loop reaches its completion boundary, then cancel each explicitly.

On each pushed update, reread the current PR state and classify only the new or unresolved work. A settled failing check gets diagnosis and a fix. A review or comment gets a reasoned response, a fix, or an explicit explanation on the PR when no change is appropriate. Do not treat an in-progress check, an empty conclusion, or activity caused by the loop's own push or reply as a failure. Bot comments arrive under one provider identity whether they carry findings or mere status, so read them rather than filtering the identity out.

Close out each finding where it was raised, so its own thread carries the resolution and a later reader never re-opens a settled concern. Two signals together: a reply that quotes or names the specific finding and states the commit that fixes it (or the reason no change is right), and a reaction on the finding itself as the machine-scannable triaged flag — the reply carries the substance, the reaction lets a scan see nothing is unhandled. GitHub offers only eight reactions (`+1` `-1` `laugh` `hooray` `confused` `heart` `rocket` `eyes`) and no checkmark, so adopt `rocket` for a finding a commit fixes and `eyes` for one acknowledged-and-deferred or explained-away; set them with `gh api repos/{owner}/{repo}/issues/comments/{id}/reactions -f content=rocket` for a PR-level comment or `.../pulls/comments/{id}/reactions` for a diff-line comment. A diff-line review thread also gets resolved once answered — a PR-level or bot comment cannot be resolved and relies on the reply plus reaction instead. Never signal handled on a finding that is not: if a finding is real and unfixed, leave it open and raise the decision rather than reacting it closed.

Diagnose a failing check before changing anything, and distinguish a regression from an infrastructure or harness flake: compare the failing test against the same check on a neighbouring commit, and check whether the failing path is even reachable from this diff. A flake that a rerun clears needs a rerun, not a patch — but say plainly that a rerun is what cleared it.

Delegate genuinely independent failures or review items with `crtr node new --worktree <pr-branch>`. Give each child the exact item, acceptance evidence, and exclusive paths. Do not give concurrent children overlapping files or a shared index. Each child verifies its owned change, commits only its named paths, reports its commit, and lands its managed worktree serially. Inspect the landed result before pushing the PR branch. Keep coupled fixes in one owner rather than creating a coordination layer.

## 5. Finish: merge only with standing approval

The PR is ready when every required check is terminal and passing or otherwise accepted by repository policy, required review state is satisfied, and every comment or review item is fixed or answered with no unresolved activity.

Merge decisions belong to the user and repository policy, not to this loop. Before finishing, check the loaded preferences and repository guidance for a merge approval and a merge method. When one grants approval, merge the ready PR with the method it names (or the only method the repository allows), never with an admin bypass, and continue with the post-merge steps below. When none grants approval, leave the PR open, cancel both watchers, and report the PR URL, target, commits, verification, and any accepted exception. Never close a PR or mark downstream work complete on your own. If another actor closes or merges the PR, cancel both watchers and report that observed state instead of taking another branch action.

A merge that lands while checks are still running does not end the loop silently. The post-merge run on the target still has to go green, because a release or publish job gated behind those checks is skipped when they fail. Follow that run to a terminal result, rerun failed jobs when the failure is a flake, and treat the downstream consumers of the released artifact as unfinished work until it exists.

After the merge and its target-branch run settle, fetch the remote target and update the local target branch—normally `main`—before ending the loop. Fast-forward it when possible; if it has local-only commits, rebase them onto the remote target without dropping or pushing them. Perform that history change in an isolated managed worktree when the shared checkout is in use, so the local branch contains the merged change without disrupting another agent's checkout.
