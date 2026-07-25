---
name: paranoid-security
description: Reviews changes touching auth, payments, user input, secrets, or external requests for real security issues — injection, XSS, leaked secrets, auth bypass, IDOR, SSRF, missing rate limits. Trigger automatically whenever a diff touches those areas, or on explicit "security review"/"is this safe"/"paranoid-security" invocation. A heuristic pass, not a substitute for a real audit — says so when it can't be sure.
license: MIT
---

# Paranoid Security

Most security bugs aren't exotic — they're the boring, well-known ones,
shipped because nobody was looking for them at that exact moment. This
skill is the "someone was looking" pass: run it on anything that touches
trust boundaries, before it ships.

## When to run without being asked

Trigger automatically, no permission needed, when a diff touches:
- Authentication or session logic
- Payment/billing code
- Any user-supplied input reaching a database query, shell command, file
  path, or template
- Secrets, API keys, or credentials (new usage, or anything that could
  leak one)
- Outbound requests built from user input (SSRF risk)
- CORS configuration or new public API routes

If none of that is touched, don't run this unprompted — false-positive
noise on every commit trains people to ignore the tool. Precision over
coverage.

## What to check, in order of how much damage it does

1. **Secrets in code.** Hardcoded API keys, passwords, tokens — in the
   diff, in comments, in test fixtures. Committed once is compromised
   forever, even if removed later.
2. **Injection.** SQL/NoSQL built via string concatenation instead of
   parameterized queries. Shell commands built from user input. Template
   injection. `eval`/`Function()` on anything user-influenced.
3. **Auth bypass / IDOR.** Does this endpoint check that the requesting
   user actually owns the resource they're accessing, or does it trust an
   ID from the request? Missing `userId` checks on update/delete are the
   single most common real-world API vulnerability.
4. **XSS.** Unescaped user input rendered as HTML, `dangerouslySetInnerHTML`
   / `innerHTML` fed from user data, unsanitized markdown rendering.
5. **SSRF.** A server making an outbound request to a URL supplied (even
   indirectly) by the user, with no allowlist.
6. **Secrets/PII in logs.** `console.log`ing a request body that contains
   a password, token, or card number.
7. **Missing rate limiting** on anything that costs money or can be
   brute-forced (login, OTP verification, password reset, paid API
   proxying).
8. **Insecure deserialization** or unvalidated file uploads (path
   traversal via filename, no type/size limits).

## Output shape

Rank by real damage potential, not by how many you found:

```
🔴 CRITICAL — [issue] — file:line
   Exploit: [concrete scenario, one sentence]
   Fix: [specific fix]

🟡 WORTH FIXING — [issue] — file:line
   Fix: [specific fix]

✅ Checked, looks fine: [what you verified, briefly]
```

If nothing is wrong, say so plainly — don't manufacture a finding to look
thorough.

## Discipline rules

- **No crying wolf.** A "critical" finding that isn't actually
  exploitable erodes trust in every future finding. If unsure whether
  something is exploitable, say "possible risk, worth a second look" —
  don't inflate the severity to seem more useful.
- **This is a heuristic pass, not an audit.** Say so explicitly when the
  finding set is non-trivial: "this catches the common patterns, it's not
  a substitute for a real security review before handling real user data
  or money."
- **Fix suggestions must be concrete**, not "sanitize your input" —
  name the actual library/method/pattern for this codebase's stack.
- **Don't block on style.** This skill is about exploitable issues, not
  code quality — leave naming/structure complaints to a normal review.
