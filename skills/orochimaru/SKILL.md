---
name: orochimaru
description: Revisit pre-existing issues from past reviews and identify which are still worth fixing.
disable-model-invocation: true
---

1. Find the “🐍 Pre-existing issues” sections in the project's review threads
   for the requested period. If I say “since the last pass,” find that pass
   first. Check for more pages and report any gaps in coverage.
2. Skip empty sections and group duplicate reports by root cause. Keep links
   to the original reviews. Treat old recommendations as leads to verify.
3. Check each finding against the latest default branch, merged changes and
   open PRs. Reproduce it where practical. Set aside issues already fixed,
   covered by another PR, intentional or still unconfirmed.
4. Rank the remaining issues by impact, confidence and cost to fix. Give the
   evidence and source for each recommendation. Briefly explain what you
   skipped and why. An empty shortlist is fine.
5. Only make changes when I ask for fixes. If I request PRs, use `naruto`
   for each independent fix worth making.
