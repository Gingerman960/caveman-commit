<p align="center">
  <img src="caveman.svg" alt="A minimalist line-art caveman holding a club" width="180">
</p>

# caveman-commit

A [Claude Code](https://claude.com/claude-code) plugin that writes git commit messages in caveman speak — while keeping file paths, identifiers, and version numbers real so `git log` and `git blame` still work.

```
smash bad bug in parseAuthToken

token painting eat empty grunt and explode. me add check first.
no more explode. fire rock calm now.
```

## Install

```
/plugin install Gingerman960/caveman-commit
```

After install, the `caveman-commit` skill becomes available. Trigger it by asking Claude to "commit" or "write a commit message" — or invoke explicitly with `/caveman-commit`.

## What it does

- Inspects staged + unstaged changes (`git diff --cached`, `git diff`, `git status`).
- Identifies change type (feature, fix, refactor, docs, deps, test, perf, revert).
- Translates the prose to caveman speak using a substitution table (database → memory rock, server → big fire, bug → bad bug, …).
- Keeps file paths, function names, version numbers, and ticket IDs untouched so the log stays grep-able.
- Commits via HEREDOC so multi-line bodies survive the shell.

## What it won't do

- Use it for PR titles, changelogs, or release notes — those stay in normal English.
- Add `Co-Authored-By` or any other trailer unless you ask.
- Cavemanify identifiers in the body (`me fix \`UserSerializer\`` ✅, `me fix big snake painting` ❌).

## Manual install (no plugin system)

Copy the skill folder directly:

```bash
# user-level (all projects)
cp -r skills/caveman-commit ~/.claude/skills/

# or project-level
cp -r skills/caveman-commit /path/to/your/project/.claude/skills/
```

## License

MIT
