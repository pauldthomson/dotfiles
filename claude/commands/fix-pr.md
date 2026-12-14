## Read feedback on a pull request

From the PR's repository, set `pr` to its number. Read the inline review comments, submitted reviews and general conversation:

```bash
gh api --paginate "repos/{owner}/{repo}/pulls/$pr/comments"
gh pr view "$pr" --json reviews,comments
```

The first command returns inline comments and replies, including file paths and line numbers. Use the GitHub GraphQL API's `reviewThreads` connection if you need thread resolution status. It isn't a field supported by `gh pr view --json`.

These commands only read feedback. Don't submit a review or post replies unless asked.
