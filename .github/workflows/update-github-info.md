---
name: update-github-info
description: Refresh Mona's GitHub Info page with concise, source-backed updates from the GitHub Blog and Changelog.
intent: Keep Mona's website current with practical, source-backed GitHub updates for review.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
  model: gpt-5.6-luna
model-routing: false
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  github:
    mode: gh-proxy
    toolsets: [repos]
  edit: true
  web-fetch: 
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    draft: false
    max: 1
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md` before making changes. Use the web-fetch tool to fetch https://github.blog/latest/, https://github.blog/changelog/, and https://awesome-copilot.github.com/workflows/.

Use the fetched pages to identify a small number of recent, relevant updates and useful Awesome Copilot workflows that help developers learn GitHub faster. Include a verified item from each source when one is available. Do not invent titles, dates, claims, or URLs. Keep summaries short and practical, and cite the original source for every item.

Preserve the existing editorial content. Add or refresh a `## Latest GitHub Updates` section in `site/content/github-info.md`, with each item as a `###` heading, one short summary paragraph, and a source line in this format: `Source: Month D, YYYY - [GitHub Blog](direct article URL)`, `Source: Month D, YYYY - [GitHub Changelog](direct article URL)`, or `Source: Awesome Copilot Workflows - [Workflow title](direct workflow URL)`. Put dated updates newest first, avoid duplicates, and keep the section to at most six items. Follow the existing Markdown structure expected by the site's content parser.

If either required page cannot be fetched, do not make a partial update; report the run as incomplete with the unavailable source. If both pages are available but there are no qualifying new updates or the file would not change, call `noop` with a brief reason.

Propose changes only through the configured `create-pull-request` safe output. Open a non-draft pull request with a concise summary and source links for Mona to review. Do not write directly to a branch or use GitHub write tools, APIs, or shell commands.