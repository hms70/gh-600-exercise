---
name: update-github-info
description: Keep the GitHub Info page current with practical, source-backed updates.
intent: Keep Mona's GitHub Info page current with concise developments that help developers learn GitHub.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
checkout: {}
engine:
  id: copilot
  copilot-sdk: true
model: gpt-6-luna
network:
  allowed:
    - copilot
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  cli-proxy: false
  bash: false
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    title-prefix: "[GitHub Info] "
    reviewers: [mona]
    draft: false
    if-no-changes: warn
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Web-fetch all three sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Select up to three recent updates or useful workflows that fit the page's existing themes. Verify each detail on its source page, avoid items already covered in the page, and keep the summaries short and practical. Edit only `site/content/github-info.md`; link each addition to its original source, identifying it as a GitHub Blog, Changelog, or Awesome Copilot item, and preserve the page's existing style.

Open a pull request for Mona to review using the configured `create-pull-request` safe output. Summarize the changes and their sources in the PR description. Do not write directly to GitHub or change any other file. Do not auto-compile this workflow or any other workflow, and never run `gh aw compile`; workflow compilation is a maintainer action. If neither source has a useful, uncovered update, make no edit and call `noop` with a brief reason. If required source material cannot be retrieved or verified, do not guess or open a PR; call `report_incomplete` with the missing evidence.
