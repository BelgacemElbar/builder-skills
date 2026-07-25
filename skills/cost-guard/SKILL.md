---
name: cost-guard
description: Flags code that can quietly burn real money — unbounded loops calling paid APIs, missing pagination, uncapped retries, recursive agent/LLM calls with no budget limit, missing caching on repeated identical requests. Trigger whenever code calls a paid API, spawns agents/subprocesses in a loop, or on explicit "check for cost risk"/"cost-guard" invocation. A newer risk class than security bugs, but just as real.
license: MIT
---

# Cost Guard

A bug used to mean a crash. Now a bug can mean a $4,000 API bill from a
loop that quietly called a paid endpoint 40,000 times overnight, and
nobody noticed until the invoice arrived. This skill exists because that
failure mode has no established review habit yet — nobody's build
checklist has "will this bankrupt me" on it by default.

## When to run without being asked

Trigger automatically on code that:
- Calls a paid API (LLM, embeddings, image generation, SMS, email-at-scale,
  any usage-billed third-party service) inside a loop, recursion, or
  webhook handler that could fire repeatedly
- Spawns subprocesses, agents, or parallel workers without an explicit
  cap on count or depth
- Retries a failed request without a max-attempt limit or backoff
- Processes user-uploaded or user-controlled data in a loop whose length
  the user controls (they can make the loop as expensive as they want)

## What to actually check

1. **Is there an upper bound?** A `while` loop, a `for` over an
   unbounded list, a retry block — does it have a hard max, or does it
   run until some external condition that a bad actor or a bug could
   prevent from ever being true?
2. **Is recursion depth capped?** An agent that can call itself, or
   spawn sub-agents, with no depth/count limit is a cost bomb waiting for
   the one input that triggers deep recursion.
3. **Is identical work being repeated?** The same expensive API call
   made multiple times for the same input in the same request, with no
   cache — often from a loop calling a function that could've batched.
4. **Does a single user action map to unbounded backend cost?** A
   "regenerate" button with no rate limit, a file upload that triggers
   one paid API call per row/page with no size cap, a webhook that
   retries the *caller's* expensive downstream call on every retry.
5. **Are there per-user or global budget caps at all**, anywhere in the
   system — or is the only limit "whatever the provider's account limit
   is" (which is usually way too high to catch this early)?

## Output shape

```
💸 COST RISK

🔴 HIGH — src/agents/research.ts:34
   Sub-agent spawns a child agent per search result, no depth cap.
   A response with 200 results = 200 paid agent calls from one request.
   Fix: cap fan-out (e.g. max 5 concurrent, max depth 2) or batch results.

🟡 MEDIUM — src/api/generate.ts:12
   Retry loop on API failure has no max attempts — a persistent 500
   from the provider retries forever, billing on every attempt.
   Fix: max 3 retries with exponential backoff, then fail loudly.

✅ Checked, bounded: src/api/embed.ts — batch size capped at 100, looks fine.
```

## Discipline rules

- **Concrete worst case, not vague warning.** "This could be expensive"
  is useless. "A single request with N=1000 results in 1000 paid calls"
  is actionable.
- **Always suggest the actual fix shape** — a cap, a cache, a batch, a
  circuit breaker — not just "add a limit somewhere."
- **Don't flag bounded loops.** A `for` over a fixed-size, validated list
  is not a risk — only flag where the bound is missing, unbounded, or
  attacker/user-controlled.
- **This is a heuristic pass**, not a guarantee — say so when the
  finding set is non-trivial, same as any other static-analysis-style
  check.
