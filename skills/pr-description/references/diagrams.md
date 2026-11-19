# Publishing a PR diagram

Only publish as part of an authorised PR creation or update. For a draft
description or a local preview, stop at local files. Check the image and text
for sensitive details. Use a temporary directory outside the repository for
the Markdown and PNG. Do not add generated files to the diff or post a comment.

Choose **one** destination. Honour the user's choice. Keep the PR description
understandable without opening an image.

## Architecture, data flows and comparisons: PR artifact

Use a named Markdown artifact with a PNG attachment, not an Actions artifact.
Create the PR first if needed and use its returned URL. From the temporary
directory, write `report.md` with a short explanation and meaningful alt text:

```md
The API queues email delivery rather than waiting for it during checkout.

![The API writes the order and publishes an event for the email worker](./flow.png)
```

Check the target, head and existing artifacts first. Set `pr_url` to the
target PR URL and `head_sha` to the full commit ID used to draw the diagram.

```sh
gh pr view "$pr_url" --json headRefOid --jq .headRefOid
gh pr-artifact list "$pr_url" --commit all --json number,name,creator,commitOid,url
```

If the head differs, stop and recheck the diff and drawing against the new
head. Reuse a stable name for the same report by the same author. Do not
replace an unrelated report or republish an unchanged report for the same
commit. Repeat `--attach` for a second image referenced in a comparison.

```sh
gh pr-artifact publish "$pr_url" --name "Architecture" --commit "$head_sha" \
  --body-file report.md --attach ./flow.png
```

Use the returned artifact number to verify the commit and that GitHub replaced
the local path with an uploaded image URL. Return the artifact URL with the PR.

```sh
gh pr-artifact view "$pr_url" "$number" --json url,commitOid,body
```

## Small overview: inline in the PR description

If a single compact image belongs next to the explanation, reference it in
the complete PR body as `![Descriptive alt text](./flow.png)`. From the checkout,
pass `--body-file "$dir/description.md" --attach "$dir/flow.png"` to the normal
`gh pr create` or `gh pr edit` command, where `dir` is the temporary directory.
Reuse the uploaded URL if the image is unchanged. Otherwise replace the image
in place rather than appending duplicates. Preserve contributor content and
other attachments.

## Updates and failures

Artifact versions are commit-specific. Publish under the same name for a new
head if the diagram is still useful. Do not delete artifact history.

If tooling, preview access, permissions or validation prevent publication,
keep the description text-only and report the limitation to the user. Upload
errors can leave a PR or artifact saved. Inspect the actual result before any
retry; never blindly recreate the PR or leave a broken local image reference.
