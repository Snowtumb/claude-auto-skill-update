# LinkedIn Post

---

Claude Code skills are written at a point in time. Codebases evolve — libraries get upgraded, patterns change, conventions shift — but skills don't update themselves.

You wrote a Cloud Functions skill six months ago referencing `firebase-functions` v1 patterns. Your codebase migrated to v2. The skill now teaches Claude outdated code. You don't notice until Claude generates something wrong and you spend time debugging the mismatch.

Skills drift silently. That's the problem I built AutoSkillUpdate to solve.

**What it does:**

`/updateskill` scans your codebase, compares it against your existing skills, fetches the latest library documentation via Context7, and generates a drift report — showing exactly what's outdated, what's missing, and what's deprecated. With evidence. File paths. Line numbers. No hallucination.

Then it rewrites the skill for you — only after you approve.

`/fitmyproject` takes any third-party skill and rewrites it to be fully specific to your project. No generic advice. Every assertion is tailored to your codebase — your conventions, your architecture, your file paths, your dependency versions.

**How to use it:**

1. Install the plugin:
```
claude plugin marketplace add Snowtumb/claude-auto-skill-update
claude plugin install auto-skill-update@claude-auto-skill-update
```

2. Update a specific skill:
```
/updateskill front-end
```

3. Update all skills at once:
```
/updateskill --all
```

4. Adapt someone else's skill to your project:
```
/fitmyproject react
```

Safe by default — never writes without your confirmation. Evidence-based — every finding backed by real code references.

If you use Claude Code skills, they're probably already drifting. Now there's a fix.

GitHub: github.com/Snowtumb/claude-auto-skill-update

#ClaudeCode #AI #DeveloperTools #OpenSource
