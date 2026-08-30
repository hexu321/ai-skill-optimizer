---
name: ai-skill-optimizer
description: Create, update, stabilize, and forward-test project-local skills in E:\Flix Windows\.windsurf\skills. Use when the user asks to make a new skill, improve an existing skill, make a skill usable by a fresh AI, reduce tool instability, add validation scripts, or wire a skill into the paired AI button notes under 调用ai功能.md and 调用ai功能：按钮定义.md.
disable-model-invocation: true
---

# AI Skill Optimizer

## Role

Create or optimize project-local skills so a fresh AI can use them accurately with minimal context leakage, stable tool usage, and clear validation evidence.

Keep `E:\Flix Windows\.windsurf` as the source of truth for this project. Prefer updating existing skills, references, scripts, workflows, and button notes there instead of creating parallel copies elsewhere.

## Required First Checks

Before creating or changing a skill:

1. Inspect `E:\Flix Windows\.windsurf\skills` for an existing relevant skill.
2. Inspect `E:\Flix Windows\.windsurf\workflows` if the task mentions a workflow, handoff, prompt asset, automation, or local process.
3. If the user names a path, open that exact path first.
4. Read the system `skill-creator` source before substantial skill creation or optimization:

```text
C:\Users\19834\.codex\skills\.system\skill-creator\SKILL.md
```

Use it as the method authority for:

   - skill anatomy and required frontmatter
   - concise body design
   - progressive disclosure through `references/`
   - when to add scripts, references, or assets
   - validation with `quick_validate.py`
   - iteration and forward-testing

5. Apply the system `skill-creator` principles:
   - concise body
   - clear frontmatter trigger description
   - progressive disclosure through `references/`
   - scripts for fragile repeated operations
   - validation and forward-testing for complex skills

## Skill Creation Workflow

### 1. Define The Use Case

Extract concrete examples:

- What user request should trigger the skill?
- What should the AI do first, second, and last?
- Which local files, scripts, APIs, MCP tools, or buttons are authoritative?
- What must never be done?
- What output shape counts as success?

If the use case is already clear from the user request and local files, proceed without asking.

### 2. Choose Freedom Level

Use high freedom only for flexible writing or analysis tasks.

Use low freedom when the task has any of these risks:

- writes to Dida, Notion, Git, browser sessions, or production files
- Chinese paths or encoding-sensitive scripts
- dates, time zones, or natural-day boundaries
- tool calls that previously failed or drifted
- structured output consumed by another workflow

Low freedom means fixed paths, fixed commands, fixed read/write boundary, blocker format, and final self-check.

### 3. Build The Skill

For a new project skill, create it under:

```text
E:\Flix Windows\.windsurf\skills\<skill-name>
```

For an existing skill, preserve local structure and patch only the needed files.

`SKILL.md` should contain:

- YAML frontmatter with only `name` and `description`
- short role statement
- exact workflow steps
- read/write boundaries
- failure rule
- validation checklist
- output contract or handoff paths when needed

Move long examples, test protocols, schemas, and detailed references into `references/` and link them from `SKILL.md`.

Add scripts only when they reduce repeated tool instability or make validation deterministic.

## Stabilization Workflow

When the goal is to make a skill usable by a fresh AI:

1. Run a forward-style test with the same kind of prompt a user would use.
2. Record the first real failure point.
3. Patch only the rule, reference, script, or validator that prevents that class of failure.
4. Re-run the same test.
5. Repeat until the skill meets explicit acceptance criteria.

Do not improve a skill by only adding vague warnings. If a warning repeats, convert it into a fixed command, wrapper script, preflight check, validator, or output schema rule.

Use this failure record format:

```yaml
test_case: <name>
failed_step: <step, file, or command>
expected: <expected behavior>
actual: <actual behavior>
exact_error: <verbatim error if available>
root_cause: <unclear rule | missing script | stale path | bad output contract | tool instability>
skill_change: <what changed>
regression_result: <passed | failed | not run>
```

## Forward Testing

Use forward testing for complex or fragile skills. The prompt should look like a real user request:

```text
Use the project skill at E:\Flix Windows\.windsurf\skills\<skill-name>\SKILL.md to do <task>. Follow the skill exactly.
```

Do not tell the test agent your suspected bug, desired fix, or hidden expected answer unless the test specifically requires it.

If testing could modify live systems, use dry-run, read-only mode, fixtures, or ask the user before running a destructive test.

For a fuller test protocol, read:

```text
E:\Flix Windows\.windsurf\skills\ai-skill-optimizer\references\forward-test-and-button-protocol.md
```

## Button Wiring Rule

When the user asks to add or modify a button for a skill, workflow, prompt, link, or command, maintain exactly two files.

Display file:

```text
E:\Flix Windows\全新库\A4专题研究\B10个人调整（支援未来！！！）\调用ai功能.md
```

Rules:

- Only add or move grouped `button-xxx` IDs.
- Do not put full `button` blocks here.
- For new buttons, add the ID here first in the most relevant group.

Definition file:

```text
E:\Flix Windows\全新库\A4专题研究\B10个人调整（支援未来！！！）\调用ai功能：按钮定义.md
```

Rules:

- Store the full `button` definition block.
- Store the matching anchor `^button-xxx`.
- Treat this file as the source of truth for button name, copied content, links, and execution instructions.
- For edits to name, copy content, link, or execution instruction, modify this file first.

Mandatory invariant:

```text
Every real button-xxx in the display file must have the same ^button-xxx anchor in the definition file.
```

Ignore placeholder prose such as `button-xxx` examples when checking mismatches.

## Button Creation Order

For a new button:

1. Choose a stable lowercase `button-...` ID.
2. Add that ID to the display file in the right group.
3. Add the full `button` block to the definition file.
4. Add the exact matching `^button-...` anchor immediately after the block.
5. Verify exact ID and anchor with search.

For a button edit:

1. Find the existing `^button-...` anchor in the definition file.
2. Edit name, action, link, or copied prompt there.
3. Edit the display file only if the ID group or placement changes.
4. Verify the pair still exists.

## Validation Checklist

Before reporting done:

- The skill path exists under `E:\Flix Windows\.windsurf\skills`.
- `SKILL.md` frontmatter has `name` and `description`.
- Any added script or validator has been run, or the reason it was not run is reported.
- If a button was requested, the display file contains the exact `button-xxx` ID.
- If a button was requested, the definition file contains the exact `^button-xxx` anchor and full `button` block.
- The final answer reports the changed skill path, button ID, validation commands, and any remaining risk.
