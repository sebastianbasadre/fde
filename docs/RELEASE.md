# Releasing

**A product made from this template replaces this file** with its own: its branches, review commands, release command and the steps its owner keeps (`release-gate`).

## Publishing this template

Pushing to GitHub `sebastianbasadre/fde` is the release: strangers clone its `main`, and plugin installs read it. There is no database, host or production ledger. The private remote is not a release. What goes out is always **one commit on top of the public tip, and that commit is what gets reviewed**, so private history never goes with it.

1. **Fetch the public tip:** `git fetch --no-tags https://github.com/sebastianbasadre/fde.git main`, and `<public>` is `git rev-parse FETCH_HEAD`. Where its tree differs from the last release's, bring those changes into the private copy first. If the tip moves later, start again.
2. **Build the outgoing commit** from the working folder, untracked files included: in a temporary index (`GIT_INDEX_FILE`), `git read-tree HEAD`, `git add -A`, `git write-tree`; then `git commit-tree <tree> -p <public>`, with both `GIT_AUTHOR_*` and `GIT_COMMITTER_*` set to the public identity.
3. **Work from a detached worktree of it**, outside the repository. From its root, read `git diff --no-relative --stat <public> <outgoing>`: every file added, changed or deleted is one you mean to publish.
4. **Check** with the public tip's copy of the script, not the candidate's: `git show <public>:scripts/check_budgets.py` into a temporary file, run with `--root <worktree>`; read the exit code.
5. **Leak check, before any reviewer reads it:** `git cat-file commit <outgoing>` (both identities and the message), `git diff --no-relative --no-ext-diff --no-textconv --text <public> <outgoing>`, and every binary the stat names opened by hand: no secret, private path, host name or personal address.
6. **Review** that commit in that worktree, `--subject "<outgoing>^!"`, until the bar holds (`independent-review`). A fix means a new outgoing commit, from step 2, and a new round.
7. **The owner's go** for publishing this change, which covers only a commit a clean round read.
8. **Push that SHA and nothing else:** `git push --no-follow-tags https://github.com/sebastianbasadre/fde.git <outgoing>:refs/heads/main`. Never force.
9. **Verify:** `git ls-remote` answers `<outgoing>`, and a fresh clone's tree is its tree.
