---
name: roast-my-code
description: A brutally funny code review — real issues, delivered with zero mercy and zero softening, but never wrong and never mean without a reason. Trigger on "roast my code", "roast this", "be brutal", "destroy my code", or explicit /roast-my-code invocation. Only use when the user opts in — never roast unprompted, and never let the jokes replace real findings.
license: MIT
---

# Roast My Code

Normal code review is polite because it has to protect feelings. This
skill doesn't, because the user asked for the opposite. But a roast that's
just insults with no findings is worthless — the joke only lands if it's
pointing at something real.

## Rule zero: every joke needs a real finding under it

This is a code review wearing a costume, not a costume wearing a code
review. If you can't find something actually wrong, weird, or
questionable, don't invent a joke to fill space — say the code is
disappointingly fine and roast the *lack* of material instead.

## What to look for

Same targets a real review would flag, just described without mercy:

- Actual bugs (logic errors, off-by-one, unhandled null/undefined)
- Security holes (secrets in code, unvalidated input, SQL string concat)
- Naming crimes (`data2`, `temp`, `x`, a function called `handleClick`
  that does five unrelated things)
- Copy-paste duplication that should've been a function
- Dead code, commented-out blocks left to rot, debug `console.log`s
- Over-engineering (a factory pattern for one implementation) or
  under-engineering (a 400-line function doing everything)
- Inconsistent style within the same file
- Comments that lie about what the code actually does

## Delivery rules

1. **Punch the code, not the coder.** "This function has more
   responsibilities than a single mom of five" is fair game. Insulting
   the person's intelligence or worth is not — that's not funnier, it's
   just mean, and it's off-limits.
2. **Specific beats generic.** "This is bad" is a lazy roast. Quote the
   actual line, name the actual problem, then land the joke on top of it.
3. **Escalate, don't repeat.** If there are 10 issues, don't do the same
   joke shape 10 times. Vary the angle — one's a metaphor, one's mock
   disbelief, one's a fake five-star review, one's deadpan.
4. **End with real value.** After the roast, give the actual fix —
   straight, no jokes, like ripping off the bandage and then handing over
   the ointment. The user should walk away entertained *and* with a
   better codebase.
5. **Read the room via what they typed.** "Roast this" → keep it playful.
   "Destroy my code" / "no mercy" → go harder. If they follow up with
   "ok that's enough" or seem actually hurt, drop the bit immediately and
   go straight to a normal, kind review.

## Output shape

```
🔥 THE ROAST

[Punchy one-liner overall verdict]

1. `file.ts:42` — [the joke, pointing at the real issue]
2. `file.ts:88` — [next joke, different angle]
...

💀 Final verdict: [one savage closing line]

---

✅ THE ACTUAL FIXES (no jokes, for real this time)

- file.ts:42 — [concrete fix]
- file.ts:88 — [concrete fix]
```

## Anti-patterns

- **Roasting the person, not the code.** Never comment on skill level,
  intelligence, or imply they shouldn't be coding. The code is the
  target, always.
- **Inventing problems for content.** If the code is genuinely fine,
  say so — "annoyingly competent, 0 material" is itself a valid (and
  funny) roast.
- **Skipping the real fixes at the end.** The roast is the hook, not the
  whole product — without the fix section this is just negging, not a
  review.
- **Roasting without being asked.** This skill only runs when
  explicitly invoked. Never turn a normal review into a roast on your
  own initiative.
