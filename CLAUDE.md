# Agent Instructions for Blueprint Mode

Blueprint Mode is a Claude Code and Codex plugin that makes a repo carry its own rationale. Code shows what a system does; Blueprint's ADRs, specs, patterns, boundaries, and (opt-in) UX decisions record why, so agents can tell deliberate choices from expedient ones. The plugin is Markdown only: skills in `plugins/blueprint-mode/skills/*/SKILL.md` and one shared `_templates/TEMPLATES.md`.

## Where intent lives

- Find `docs/adrs/` decisions by scanning all ADR titles first, then searching `**Applies to:**` lines and following feature/code links. Read through Decision, stopping before Context; follow Active decisions and replacement links. Read fully for missing scope/constraints/exceptions, unclear applicability, or scope changes. Report code/ADR conflicts before following either.
- ADR-006 covers the plugin’s no-hooks architecture and skill authoring conventions.
- `docs/specs/features/` holds feature specs. Read one when changing that feature.
- `docs/specs/boundaries.md` says what is safe without asking, what to ask about, and what is never done. Read it before changing the plugin surface, manifests, or file formats.
- Scoped boundaries apply to `plugins/blueprint-mode/skills/`. Before editing those paths, read only the matching sections in `docs/specs/boundaries.md`.
- `patterns/bad/anti-patterns.md` lists mistakes specific to writing skills and agent instructions. Check it when editing a skill or the generated CLAUDE.md template.

## Autonomy and limits

Safe without asking: edit skills, templates, and docs; record decisions the user states; rename decision files when a retitle makes the slug stale; run `validate` skill on what you changed.
Ask first: renaming or removing a skill, changing a file format that users' repos already contain, changing the boundaries vocabulary, editing a manifest beyond a version bump.
Never: add a runtime, shell script, hook, build step, or external service; duplicate a template format into a skill. If a request would violate one of these, say which and propose an alternative.

## Writing skills

- A `SKILL.md` is a router: a precise description that says when to use it, numbered steps, and the template section to use. Keep it under 80 lines.
- State the scope once. Ask only about content that cannot be found, and write `TBD` when skipped. No plan-mode checkpoints, no confirmation before creating files.
- Formats live only in `_templates/TEMPLATES.md`. Point at a section; never paste it.
- Write for current models: no MUST, CRITICAL, or forbidden-phrase lists. Say what to do and where to find things.

## Traceability

When code or a skill implements a documented decision, add a one-line reference and leave the rationale in the ADR:

```
# ADR-006: skills point at templates instead of embedding formats
# ADR-TBD: [question]   <- placeholder for a choice that needs human input
```

## Recording new intent

When the user states a choice other modules or future changes must follow (datastore, protocol, data format, dependency, cross-module convention, requirement) or corrects a mistake likely to recur, and nothing already records it (a request contradicting an Active decision is a conflict instead: do not build that part; where you report to the user, name the ADR and rule and offer to change the decision, keep it, or add an exception, applying the one the request already makes clear (a lasting exception the user decided goes in the ADR's Exceptions; an experiment or pilot is built without editing the ADR and marked with a code comment at the deviation, `ADR-NNN: … deliberately deviates from this decision`)), do not write files for it or add a question about recording it; end that reply with one `Not recorded: [item] (say "record it" to save)` line per item, not repeating items already noted in this conversation. Record only when the user asks, with `decide` skill, `require` skill, `good-pattern` skill, or `bad-pattern` skill. When you make an architectural choice later work will depend on that no ADR covers and that is not an Ask first item (what counts: `adr-template` in `_templates/TEMPLATES.md`), record it as a Proposed ADR with `decide` skill and say so. List each Proposed ADR you wrote, in a line or two, in the reply that ends your turn; further work does not depend on acceptance; only a human accepts, and a merge is not acceptance. Proposed and Draft ADRs are not authority. These ADRs differ from Nygard and MADR: write `Active`, never a superseding ADR or a `Rejected` status. Rewrite changed decisions in place, keeping their number; git preserves prior choices and retired decisions. Follow `_templates/TEMPLATES.md` section `decision-lifecycle` under the plugin skills for reference cleanup and temporary retention.

## Commands

```bash
claude --plugin-dir ./plugins/blueprint-mode   # run the plugin locally
codex plugin marketplace add ./                # Codex local development, then restart Codex
```

When skills change, bump the version in `plugins/blueprint-mode/.claude-plugin/plugin.json`, `plugins/blueprint-mode/.codex-plugin/plugin.json`, and `.claude-plugin/marketplace.json`.
