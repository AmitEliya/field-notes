# Pull Requests

- A PR can't delete commits from history. To undo a change through a PR, use git revert, which adds a new commit that reverses the old one.
- Don't work directly on main. Every change starts on its own branch, so each PR contains only what belongs to it.
- Pushing more commits to the same branch updates the open PR automatically.
- After a PR is merged on GitHub, the local main doesn't update by itself. Run git switch main and then git pull.
- If the Merge button is greyed out, the usual causes are a merge conflict, CI checks that failed or are still running, or a missing required review.
