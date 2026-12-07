---
name: kakashi
description: Use when the user says "kakashi".
---

Use `akatsuki` to review the current branch and the associated PR. Identify:
- correctness, tests and security issues.
- maintainability issues, like duplicate code or opportunities to write simpler or more idiomatic code. Check if this is the simplest possible solution.

If an issue is pre-existing (i.e. it wasn't introduced in this PR), report it under the section "🐍 Pre-existing issues".
If the PR is in a GitHub stack, don't report issues that will be fixed in subsequent PRs.

When using a tool (eg a linter) verify that it is the last version and use it if compatible.

In the summary to report to the user provide the following sections when necessary (eg if there are no blocking issues, omit the "🔴 Blocking" section):
- ✅ Correct
- 🔴 Blocking
- 🟡 Should fix
- 🔵 Nits and simplifications
- 🐍 Pre-existing issues
- any other section you like
