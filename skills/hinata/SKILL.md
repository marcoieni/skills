---
name: hinata
description: Test a running app and identify bugs and opportunities to improve the product.
disable-model-invocation: true
---

1. Use the app as a user would. Map the main flows in scope and exercise the
   transitions between them, including interruptions, cancellation and restart.
   Keep testing after the first bug. Use a test profile or isolated build when
   possible and restore any settings you change.
2. Reproduce failures. For UI issues, capture the affected state when possible.
   If you can't exercise a flow, say what blocked it and what remains unverified.
3. For a broader audit, also look for UX and accessibility problems, simpler
   implementations and wasteful resource use. Measure performance under
   comparable conditions before claiming an improvement.
4. Rank findings by user impact. Separate confirmed bugs from suggestions.
   For each bug, give the shortest reproduction, expected behavior, actual
   behavior and supporting evidence.
5. If I asked for fixes, check current code and open PRs for overlapping work.
   Group related fixes, then repeat the original steps to verify each fix.
   Use `naruto` if I asked for PRs.
