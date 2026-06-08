# Forward Test And Button Protocol

## Purpose

Use this reference when a skill must be stable enough for a fresh AI to use without hidden context.

## Forward Test Prompt Pattern

Use prompts that resemble real user requests:

```text
Use the project skill at E:\Flix Windows\.windsurf\skills\<skill-name>\SKILL.md to <real task>. Follow the skill exactly.
```

Avoid prompts like:

```text
Review this skill and tell me what is wrong with it.
```

That checks criticism, not operational reliability.

## Minimum Test Set

Use at least these cases for fragile skills:

- normal case: all required facts or files exist
- optional-missing case: optional fact is missing and should become `unverified_facts`
- required-missing case: necessary fact is missing and the skill must stop with a blocker report
- boundary case: the user asks for something close to but outside the skill scope

## Acceptance Criteria

A skill is stable enough when a fresh AI can:

- trigger the skill from the user request
- identify the authoritative local files
- follow the intended step order
- use fixed commands and paths correctly
- stop on required blockers instead of guessing
- avoid prohibited writes
- produce the required output contract
- hand off to the correct next workflow or button

## Button Pair Validation

For button changes, always validate the exact pair:

```powershell
rg -n "button-example" "E:\Flix Windows\全新库\A4专题研究\B10个人调整（支援未来！！！）\调用ai功能.md"
rg -n "\^button-example" "E:\Flix Windows\全新库\A4专题研究\B10个人调整（支援未来！！！）\调用ai功能：按钮定义.md"
```

Do not count prose examples like `button-xxx` as real buttons.

