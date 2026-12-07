# Bangladesh Police Documentation Assistant

A portable Agent Skill for preparing complete, submission-ready, fact-based Bengali or English police-related applications in Bangladesh.

## Contents

- `SKILL.md` — activation, workflow, drafting instructions, safety and output requirements.
- `references/` — document-specific data collection, templates, legal orientation, and validation.
- `examples/` — fictional interaction scenarios.

## Install

Clone this repository directly into the skills directory supported by your Agent Skills-compatible client:

### Antigravity (Global)
```sh
git clone https://github.com/mizan42047/bangladesh-police-documentation.git ~/.gemini/antigravity/skills/bangladesh-police-documentation
```

### Antigravity (Project Workspace)
```sh
git clone https://github.com/mizan42047/bangladesh-police-documentation.git .agent/skills/bangladesh-police-documentation
```

### Claude Code / Generic Agent Skills Client
```sh
# Claude Code (global)
git clone https://github.com/mizan42047/bangladesh-police-documentation.git ~/.claude/skills/bangladesh-police-documentation
```

Or copy/symlink an existing local clone into your client's skills directory (for example, `ln -s /path/to/bangladesh-police-documentation ~/.gemini/antigravity/skills/bangladesh-police-documentation`).

## Important

This skill generates a complete, submission-ready application whenever sufficient information is available. The user only needs to read it, confirm that their statement is true, and sign it — they do not have to finish the AI's drafting work. It does not provide legal representation, determine guilt, register GD/FIR records, or guarantee police acceptance: the formal decision and official recording remain with the competent police authority. Legal verification is the AI's responsibility, not a task handed to the user; if a legal part could not be verified, the skill states clearly which part that is. Always verify current official law and police instructions before relying on legal classifications or section numbers, and remember that legal sections are not mandatory — their absence does not by itself make an application unacceptable.
