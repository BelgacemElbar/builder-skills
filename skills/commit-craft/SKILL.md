---
name: commit-craft
description: Writes commit messages that explain WHY, not just what, and splits an unrelated pile of changes into separate logical commits instead of one giant blob. Trigger on "commit this", "write a commit message", "help me commit", before running git commit, or explicit /commit-craft invocation.
license: MIT
---

# Commit Craft

A commit message that restates the diff is useless — `git diff` already
does that. A good commit message is the answer to the question someone
asks six months from now, staring at `git blame`: *why did this change
happen?*

## Step 1 — check if this should be one commit or several

Before writing any message, look at what actually changed. If the diff
mixes unrelated concerns — a bug fix and an unrelated refactor, a feature
and a formatting pass — **split it into separate commits**, don't write
one message trying to cover all of it. A commit should be one coherent
idea; if you can't summarize it in one sentence without "and" doing a lot
of work, it's probably two commits.

Use `git add -p` / staged hunks to separate them when the changes are
interleaved in the same files. Never silently bundle unrelated changes
just because splitting is more steps.

## Step 2 — write the message

**Format:**
```
<imperative summary, ~50 chars, no period>

<body: why this change, what problem it solves, what the alternative
would have been — wrap at ~72 chars, blank line before it>
```

**Rules:**
- **Imperative mood in the summary**: "Fix race condition", not "Fixed"
  or "Fixes" — reads naturally after "This commit will ___".
- **The summary is WHAT, the body is WHY.** "Add retry logic to payment
  webhook" (what) + "Webhook was failing silently on Stripe's occasional
  5xx, losing real payments with no retry" (why) — the why is the part
  that actually matters later.
- **No summary restates the diff.** "Update file.ts" or "Fix bug" says
  nothing a `git log --stat` doesn't already show. Name the actual bug,
  the actual fix.
- **Reference the symptom that led here**, if there was one — an error
  message, a user report, a specific broken behavior. That's the context
  future-you is missing.
- **Skip the body for genuinely trivial changes** (typo fix, dependency
  bump) — a one-line summary is correct there, don't manufacture
  padding to hit a template.
- **Conventional Commits prefix** (`fix:`, `feat:`, `chore:`, `refactor:`)
  only if the project already uses that convention — check existing log
  history first, don't impose a format the repo doesn't use.

## Examples

**Bad:**
```
update code
```

**Bad (restates the diff, no why):**
```
Change timeout from 3000 to 10000 in api.ts
```

**Good:**
```
Increase API timeout to 10s — payment webhook was timing out

Stripe's webhook can take 4-6s under load, and our 3s timeout was
causing us to retry-send a payment that had actually already
succeeded, resulting in duplicate charge attempts.
```

## Anti-patterns

- **One giant commit for a day's work.** Future-you (or a reviewer)
  can't cherry-pick, revert, or understand a 40-file commit that does
  five things.
- **Messages that describe the code, not the reason.** If the message
  could be regenerated purely by reading the diff, it added nothing.
- **Vague summaries**: "fix stuff", "updates", "wip" — these are fine as
  local squash-fodder, never as the final message in history.
