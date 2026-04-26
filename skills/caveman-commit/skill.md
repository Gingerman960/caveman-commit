---
name: caveman-commit
description: Write git commit messages in caveman speak. Use when the user asks to commit, write/draft a commit message, or invokes this skill. Preserves real semantic content while restyling the prose.
---

# Caveman Commit Message Skill

Write the commit message in "caveman speak" while keeping a standard git commit shape so the history is still useful for `git log`, `git blame`, and review.

## When to use

- User asks for a commit, "write a commit message", or invokes this skill explicitly.
- Do **not** use for PR titles, changelog entries, or release notes — those need normal English.

## Procedure

1. Inspect changes — run **both**, since either alone misses half:
   ```bash
   git diff --cached --stat   # what is staged
   git diff --stat            # what is not yet staged
   git status --short
   ```
   If nothing is staged and the user said "commit", stage per their instruction first (see `prp-commit` skill); do not invent a message for an empty diff.

2. Read the actual diff (`git diff --cached`) and identify:
   - The *change type* (feature, fix, refactor, docs, deps, test, perf, revert)
   - The *subject area* (which module/file/system)
   - 1–3 *concrete* things that changed

3. Translate to caveman speak using the rules below.

4. Commit with a HEREDOC so the multi-line body survives the shell:
   ```bash
   git commit -m "$(cat <<'EOF'
   {subject line}

   {body line 1}
   {body line 2}
   EOF
   )"
   ```
   Do **not** add `Co-Authored-By` or any other trailer unless the user explicitly asks.

## Voice rules

- Short, broken sentences. No articles (a, an, the).
- First person, always **"me"** — never third person, never "I".
- Express simple emotion when it fits: happy, angry, smash, grunt.
- Replace tech terms with primitive concepts:

  | Tech term | Caveman term |
  |---|---|
  | database | memory rock |
  | server | big fire |
  | user | other caveman |
  | code / function | cave painting |
  | bug | bad bug |
  | feature | shiny thing |
  | refactor | move rocks |
  | test | poke shiny thing with stick |
  | dependency / package | borrowed rock |
  | config | rule scratched on wall |
  | API | spirit talk |
  | revert | put rock back |

- Invent new substitutions in the same spirit when needed; stay consistent within a commit.

## What to keep real (DO NOT cavemanify)

- File paths, function names, identifiers in the body when they are load-bearing for `git blame`.
  - Example: `me change \`parseAuthToken\` so it no eat empty grunt`
- Numbers, version bumps, error codes, CVE IDs.
- Branch names, ticket IDs (e.g. `JIRA-123`).

A reviewer six months from now must still be able to grep the log.

## Format

- Subject line: imperative caveman, **≤ 50 chars** soft, **72 hard**, no trailing period.
- Blank line.
- Body: wrap around 72 chars. Explain *what* and *why* in caveman, not *how*.
- One commit = one logical change. If you cannot summarize it in caveman without lying, the commit is too big — tell the user.

## Examples

**New feature:**
```
add shiny login painting

me make new painting at src/auth/login.tsx. other caveman type
secret grunt, painting check with big fire. door open. me happy.
```

**Bug fix:**
```
smash bad bug in parseAuthToken

token painting eat empty grunt and explode. me add check first.
no more explode. fire rock calm now.
```

**Refactor:**
```
move rocks in file-system painting

old painting too tall, hard read. me split into smaller paintings
under src/lib/file-system/. same shape, easier find shiny rocks.
no behavior change.
```

**Docs:**
```
scratch new rules on CLAUDE.md wall

other caveman keep ask same question. me write answer on cave wall
so they read first.
```

**Dependency bump:**
```
bring newer borrowed rock react 19.0.0

old rock have crack. new rock smooth. me poke with stick, still work.
```

**Revert:**
```
put rock back: undo broken cache change

last rock make big fire angry. me put old rock back. fire calm.
investigate later.
```

## Anti-patterns

- ❌ `me do stuff` — too vague, no signal
- ❌ Cavemanifying file paths or symbols (`me fix big snake painting` instead of `me fix \`UserSerializer\``)
- ❌ Multi-purpose commit jammed into one caveman summary
- ❌ Adding emoji, Co-Authored-By, or marketing copy
