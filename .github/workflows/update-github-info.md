---
name: update-github-info
description: Propose practical, sourced updates to the GitHub Info page for Mona's review.
intent: Keep the GitHub Info page useful and current with concise, verified guidance for developers.
on:
  workflow_dispatch:
  schedule:
    - cron: "17 9 * * *"
permissions:
  contents: read
  pull-requests: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    base-branch: main
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Fetch
both `https://github.blog/latest/` and `https://github.blog/changelog/` with the
web-fetch tool. Use only facts verified in those official sources.

Update `site/content/github-info.md` with concise, practical information that
helps developers learn GitHub faster. Keep useful existing content, and add or
revise only material supported by the fetched sources. Cite the relevant
original GitHub Blog or Changelog entry with a link whenever you use it; do not
present an uncited or speculative change as fact.

If you make a meaningful update, open one focused, non-draft pull request
against `main` for Mona to review. Summarize the changes and list their source
links in the PR description. Do not write directly to `main` or use any GitHub
write path other than the configured `create-pull-request` safe output.

If the sources contain no useful new information, or the page needs no
meaningful change, call `noop` with a brief reason. If you cannot read the notes,
page, or either required source, call `report_incomplete` with the missing
evidence; do not create a speculative pull request.
