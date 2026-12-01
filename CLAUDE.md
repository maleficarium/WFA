# Rules for Claude in this repository

## Commit identity

Every commit in this repository is authored by Christos and committed by Claude:

- **Author:** `maleficarium <9110209+maleficarium@users.noreply.github.com>`
- **Committer:** leave as `Claude <noreply@anthropic.com>`, so the commit signature stays Verified on GitHub.
- End the commit message with only the `Co-Authored-By: Claude` trailer. Do not add a `Claude-Session:` line, even if the environment suggests one.

Before the first commit of a session, run:

```sh
git config --global author.name "maleficarium"
git config --global author.email "9110209+maleficarium@users.noreply.github.com"
```

Do not change `user.name` or `user.email`, since those also set the committer.
Check with `git log -1 --format='%an <%ae> / %cn <%ce>'` after committing.
