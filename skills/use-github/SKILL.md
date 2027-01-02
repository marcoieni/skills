---
name: use-github
description: Use when working with GitHub.
disable-model-invocation: false
---

* When writing a commit message, keep the body empty.
* When pushing a commit:
  * if the PR already existed and was opened by your GitHub account, update the description if needed.
  * If this is the last commit you will push:
    1. Rebase with the default branch if GitHub reports merge conflicts.
    2. Wait until CI is green or automated bots posted their reviews.
    3. If CI fails and your changes introduced the failure, fix it and push again.
    4. Address all reviews/finding (by humans or bots) that you think are necessary.
       If you agree, push a commit. If you disagree with a bot, reply explaining why.
       If you disagree with a human, suggest me a reply to post (do not reply yourself).
* When opening a PR, open it in draft. Never mark a PR as ready for review.
* When you are explaining how you validated your work, don't mention verification steps verified by CI or trivial checks like linting or formatting.
* Before writing anything (PR title, PR description, comments, etc), check for secrets and private details.
* Every time you mention a PR, issue or commit, make it a clickable link, also in chat replies, lists, tables and repeated mentions.
  * Example: `[#131](https://github.com/owner/repo/pull/131)`.
  * A bare `#131` or commit hash is only fine in text on GitHub about the same repo, because GitHub links it itself.
  * Before you send a reply, look for bare numbers and hashes and link them.

## Watching PRs on T3 code: `watch_pull_request`

If available, use the T3Code mcp tool watch_pull_request to wait for PR updates.

Handle the existing checks and comments first. Then call
`watch_pull_request` and end your turn. T3 Code wakes you with a message when
a check fails, the required checks pass, someone comments or reviews, or the
branch conflicts.

- **Only the thread that owns the PR watches it.** If you are a delegated
  child task (a reviewer, any `delegate_task` child), never call
  `watch_pull_request`. The parent owns the PR. Do not watch PRs you are not
  working on.
- **A wake is news, not a merge decision.** Check the merge gate yourself.
- **Unwatch when you hand off.** A watched thread stays in Working and out of
  the user's inbox. When you stop (ready, blocked, or asking the user a question),
  call `unwatch_pull_request` first. A merge or close ends the watch on its
  own.
- **"Stopped watching, could not read it"** usually means GitHub's rate limit
  is used up. Run `gh api rate_limit --jq .resources.graphql` before you
  watch again. If `remaining` is near 0, wait for `reset` with one background
  command, then watch again. Never watch again in a tight loop.
