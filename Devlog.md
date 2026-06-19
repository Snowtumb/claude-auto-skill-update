# Development Log

## 2026-06-18 — v1.0.4 Robustness & Modernization

### What
Self-applied the plugin's own purpose to itself. A full drift scan of all components came back largely clean (versions consistent, Context7 tool names already current); fixed four genuine robustness/modernization gaps.

### Changes
- **Fully-qualified plugin component references.** `updateskill` (Steps 5, 9) and `fitmyproject` (Steps 4, 7) now address sibling agents/skills by their `auto-skill-update:<name>` form (e.g. `auto-skill-update:skill-writer`) instead of bare names, which the Skill/Agent tools resolve unreliably.
- **Parallel-dispatch wording.** Both orchestrators now state the current idiom explicitly: issue both Agent tool calls in a single message (parallel tool use).
- **AskUserQuestion adoption.** The structured-prompt tool is now preferred for the fixed-choice prompts — `updateskill` scan mode (Step 4) and confirmation (Step 8), `fitmyproject` save location (Step 6) — with the original text prompts kept as fallback. Skill-selection lists stay as text (count can exceed AskUserQuestion's 4-option cap).
- **doc-fetcher Context7 portability.** Tool allowlist broadened to the union of plugin (`mcp__plugin_context7_context7__*`) and standalone (`mcp__context7__*`) Context7 names; body generalized to use whichever is present and to return an empty report (not fail) when Context7 is absent.

### Considered but rejected
- Adding a `tools:` frontmatter block to the SKILL.md files (suggested by analysis). Claude Code skills do not use a `tools:` field — only agents do — so it would be inert at best and could wrongly restrict the orchestrators.

---

## 2026-03-20 — /fitmyproject Feature (Skill Adaptation)

### What
Added `/fitmyproject` command — takes any third-party skill (marketplace plugin, file path, or GitHub URL) and rewrites it to be fully specific to your project. Complements `/updateskill` (which keeps existing skills current) by making someone else's skill yours from the start.

### New Components
- `skills/fitmyproject/SKILL.md` — Orchestrator with 8-step flow: parse input, resolve source, analyze, dispatch parallel agents, merge, confirm + save location, invoke writer, preview + write
- `agents/project-scanner.md` — Deep-scans the project to extract identity (conventions, architecture, file paths, naming patterns, dependency versions). Different from skill-analyzer: extracts a positive project profile, not a drift comparison.
- `skills/project-skill-writer/SKILL.md` — Full rewrite engine. Unlike skill-writer (which preserves identity), this creates a new skill identity: renames for the project, sets v1.0.0, replaces all generic content with project-specific assertions.

### Design Decisions
- Mirror the existing 4-component pipeline pattern (orchestrator + 2 parallel agents + writer)
- Reuse doc-fetcher agent as-is — both pipelines benefit from latest library docs
- Separate project-scanner from skill-analyzer because the jobs are fundamentally different (extract identity vs detect drift)
- Separate project-skill-writer from skill-writer because the philosophies are opposite (create new identity vs preserve identity)
- Always deep scan — no scope confirmation. The whole point is maximum project specificity.
- Adapted skills start at v1.0.0 regardless of source version
- Ask for save location each time (no default) since the adapted skill is new
- Three source types: installed plugin name, file path, GitHub URL (with blob-to-raw conversion)

### Files Modified
- `bump.sh` — Now updates 7 version files (was 5)
- `plugin.json` / `marketplace.json` — Updated descriptions and keywords
- `CLAUDE.md` — Architecture section expanded for both pipelines
- `README.md` — Added /fitmyproject features, pipeline diagram, command reference, updated components table and project structure

---

## 2026-03-16 — Project Inception & v1.0.0 Design

### What
Created the AutoSkillUpdate plugin — an open-source Claude Code plugin that automatically detects and updates outdated skills.

### Design Decisions
- Multi-skill + multi-agent architecture (updateskill orchestrator, skill-analyzer agent, doc-fetcher agent, skill-writer skill)
- Always confirm before writing changes (safety first)
- Context7 integration for fetching latest library documentation
- Support for targeted, interactive, batch, and dry-run modes
- Full scan as default with smart sampling option for large codebases

### Architecture
- `updateskill` skill: User-facing entry point, orchestrates the workflow
- `skill-analyzer` agent: Scans codebase for drift (CLAUDE.md, devlogs, source files)
- `doc-fetcher` agent: Fetches latest docs via Context7 (runs parallel with analyzer)
- `skill-writer` skill: Rewrites skill files preserving identity and style
