---
name: update-github-info
description: Fetch the latest GitHub blog information and update the site content
on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
permissions:
  contents: read
  issues: read
  pull-requests: read
  copilot-requests: write
runs-on: ubuntu-latest
engine: copilot
tools:
  github:
    mode: gh-proxy
    allowed:
      - list_pull_requests
      - pull_request_read
  web-fetch: {}
  edit: true
  bash:
    - git
    - cat
network:
  allowed:
    - github
safe-outputs:
  create-pull-request:
    title-prefix: "[ai] "
    labels: [automation, agentic]
    reviewers: [mona]
    max: 1
---

# Update GitHub Information

This workflow automatically fetches the latest GitHub blog posts and changelog,
then updates the site content with this information for Mona to review.

## Workflow Instructions

You are helping to keep the site's GitHub information up to date.

1. Read the existing context from `notes/mona-notes.md` to understand any special instructions
2. Fetch the latest posts from https://github.blog/latest/
3. Fetch the changelog from https://github.blog/changelog/
4. Update `site/content/github-info.md` with:
   - Latest blog posts (title, URL, summary)
   - Recent changelog entries
   - Any important announcements
5. Create a pull request with your changes for Mona to review

Keep the update focused and informative. Include timestamps where relevant.
