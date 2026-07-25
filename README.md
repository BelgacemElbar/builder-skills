# builder-skills

Six practical skills for AI coding agents. Install once, use whichever fits
the moment.

| Skill | What it does |
|---|---|
| 🔥 [`roast-my-code`](skills/roast-my-code/SKILL.md) | Brutally funny code review — real issues, zero mercy, always ends with the actual fix |
| 🛡️ [`paranoid-security`](skills/paranoid-security/SKILL.md) | Auto-reviews auth/payment/input-handling changes for injection, XSS, leaked secrets, IDOR, SSRF |
| ✅ [`ship-it-checklist`](skills/ship-it-checklist/SKILL.md) | Real pre-deploy check — actually runs the build and tests, doesn't just vibe-check the diff |
| 📝 [`commit-craft`](skills/commit-craft/SKILL.md) | Commit messages that explain *why*, and splits unrelated changes into separate commits |
| 💸 [`cost-guard`](skills/cost-guard/SKILL.md) | Flags code that can quietly burn real money — unbounded loops calling paid APIs, uncapped agent fan-out |
| 🦆 [`rubber-duck`](skills/rubber-duck/SKILL.md) | Socratic debugging — asks the questions that help you find your own bug, instead of just fixing it |

Every skill follows the same standard: **no invented findings, no vague
advice, concrete fixes only.** A skill that pads its output to look
thorough is worse than no skill at all — these don't do that.

## Installation

### Claude Code (recommended: marketplace)

```
/plugin marketplace add BelgacemElbar/builder-skills
/plugin install builder-skills@builder-skills
```

All six skills become available immediately — each one triggers on its
own relevant phrasing (see the table above), or you can invoke any of
them explicitly: `/roast-my-code`, `/paranoid-security`,
`/ship-it-checklist`, `/commit-craft`, `/cost-guard`, `/rubber-duck`.

### Claude Code (manual copy)

```bash
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

### Cursor

```bash
mkdir -p .cursor/rules
for f in skills/*/SKILL.md; do
  name=$(dirname "$f" | xargs basename)
  cp "$f" ".cursor/rules/$name.mdc"
done
```

### VS Code (Copilot) / Windsurf / other tools

Same pattern as any custom-instructions file — concatenate the skill(s)
you want into your tool's instructions file:

```bash
cat skills/roast-my-code/SKILL.md >> .github/copilot-instructions.md   # Copilot
cat skills/roast-my-code/SKILL.md >> .windsurfrules                    # Windsurf
```

Every `SKILL.md` is plain Markdown with a YAML frontmatter header — any
tool that accepts a custom system prompt or instructions file can use it
directly, no special parsing needed.

## Design principles

- **Every finding is real, or the skill says there's nothing to find.**
  No manufactured issues to look thorough.
- **Every fix is concrete**, named for the actual file/line/pattern —
  never generic advice like "add validation."
- **Explicit triggers.** Each skill's frontmatter states exactly what
  should invoke it, so it activates when relevant and stays quiet
  otherwise.
- **Heuristic passes say so.** `paranoid-security` and `cost-guard` are
  static-analysis-style checks, not audits — they say that explicitly
  rather than implying false confidence.

## Contributing

New skill ideas and fixes to existing ones are welcome. Keep the bar: no
padding, no invented findings, every suggestion has to be something a
real senior engineer would actually say.

## License

MIT — see [LICENSE](LICENSE).
