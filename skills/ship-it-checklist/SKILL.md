---
name: ship-it-checklist
description: A real pre-deploy check, not a vibe check — verifies secrets aren't committed, env vars are actually set, no debug logging or dead TODOs in critical paths, build passes, and tests pass. Trigger on "ready to ship", "can I deploy this", "pre-deploy check", "is this ready", or explicit /ship-it-checklist invocation. Every item is actually checked, never assumed.
license: MIT
---

# Ship It Checklist

The failure mode this skill exists to prevent: an agent says "looks good
to me!" after skimming the diff, and the user finds out three hours later
in production. Every item below gets **actually run or actually
inspected** — never answered from memory or general impression.

## The checklist

Run every item that applies to this project's stack. Skip items that
genuinely don't apply (no Stripe integration → skip the Stripe item) —
don't skip an item because checking it is inconvenient.

1. **No secrets in the diff.** Grep the actual changed files for API key
   patterns, hardcoded passwords, tokens. Check `.env` isn't accidentally
   un-gitignored.
2. **Every `process.env.X` / equivalent is documented and set.** Cross
   reference env vars used in code against `.env.example` and the actual
   deploy target's configured env vars — don't just assume they're there.
3. **No debug artifacts in critical paths.** Stray `console.log`,
   `debugger`, commented-out code blocks, `// TODO` or `// FIXME` on
   anything in the auth/payment/data-loss-risk path specifically (TODOs
   elsewhere are fine, flag but don't block on those).
4. **Build actually passes.** Run the real build command, don't assume —
   type errors and bundler issues often only surface there, not in dev
   mode.
5. **Tests actually pass**, if the project has them. Run them, report the
   real output, don't paraphrase.
6. **Error handling exists on the new/changed code paths** — an
   unhandled promise rejection or unguarded API call that will crash
   silently in prod.
7. **Migrations are safe**, if this touches a database schema — additive
   and backward-compatible, or an explicit plan for the breaking change.
8. **No test/mock keys mixed with live ones** — if this touches payments
   or any paid API, explicitly diff test-mode config against live-mode
   config; a silently-wrong mode is far more dangerous than a crash,
   because nothing visibly breaks.

## Output shape

```
📋 SHIP CHECK

✅ No secrets in diff
✅ Env vars: all 4 used vars confirmed set in .env.example
❌ Build fails — [exact error]
⚠️  2 console.log left in src/api/checkout.ts:14,29 (not blocking, but clean before shipping)
✅ Tests: 42 passed, 0 failed
⏭️  Migrations: N/A, no schema changes

VERDICT: 🛑 Not ready — fix the build error first.
```

Always end with one explicit verdict — 🟢 ready, 🟡 ready with warnings,
or 🛑 not ready — never leave the user to infer it from the list.

## Discipline rules

- **Run it, don't guess it.** "Tests should pass" is not a checklist
  item being verified — run the test command and report the actual
  result. Same for build.
- **A single 🛑 blocks the verdict**, no matter how many ✅s surround it.
  Don't average severity into a soft pass.
- **Don't pad the list.** If a project has no database, don't invent a
  migrations item to look thorough — mark it N/A and move on.
- **Re-run after a fix**, don't assume a fix worked — verify it the same
  way the original issue was found.
