---
name: update-github-info
on:
  schedule:
    - cron: daily
  workflow_dispatch:
permissions:
  contents: read
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.blog
    - github.com
safe-outputs:
  create-pull-request:
---

# Update GitHub Info

Keep Mona's GitHub Info website up to date with practical, recent GitHub guidance.

1. Read [notes/mona-notes.md](notes/mona-notes.md) for Mona's editorial guidance on tone and sourcing.
2. Web fetch `https://github.blog/latest/` for the most recent GitHub Blog stories.
3. Web fetch `https://github.blog/changelog/` for the most recent GitHub Changelog entries.
4. Update [site/content/github-info.md](site/content/github-info.md) with practical, useful updates based on what you found, following Mona's notes.
5. Open a pull request for Mona to review, describing which sources informed the update.
