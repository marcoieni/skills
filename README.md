# skills

AI skills I use.

Assumptions:

* You use GitHub for issue tracking.
* Agents have access to a GitHub account. E.g. I use [marcoienibot](https://github.com/marcoienibot).

Directories:

* `skills/`: Skills I use.
* `draft-skills/`: Draft skills I am working on (Don't install).
  I might never use them. They might be there just as ideas for the future.
* `settings/claude.json`: Claude Code settings I use.
* `settings/codex.toml`: Codex settings I use to disable the Pets skills and tools.

## 📚 Docs

* [OpenAI skills metadata](https://learn.chatgpt.com/docs/build-skills#optional-metadata)
* [Codex configuration](https://learn.chatgpt.com/docs/config-file/config-reference)
* [Claude Code settings](https://code.claude.com/docs/en/settings-reference)

## Prompt to install

Run this prompt on each machine. After pulling changes to `settings/`, rerun the merge steps to update existing installations.

```
Clone https://github.com/marcoieni/skills if absent and install the skills under `skills` for both codex and claude, globally.
Use symlinks so that when I run git pull on the repository, the skills are automatically updated.
In the codex and claude skills directories, remove symlinks that point into the clone but no longer lead to a folder containing a `SKILL.md`.
Merge `settings/claude.json` into `~/.claude/settings.json`, keeping the settings already there.
Merge `settings/codex.toml` into `$CODEX_HOME/config.toml` (default `~/.codex/config.toml`). Create it if missing.
Update matching keys in place, using the repository values and preserving all other Codex settings and comments.
```

## Inspired by

* [tstack](https://github.com/t3dotgg/tstack)
