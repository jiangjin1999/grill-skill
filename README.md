# Grill Before Goal

## Quick Start

Recommended: use this in Codex Plan mode.

Install:

```text
$skill-installer install https://github.com/jiangjin1999/grill-before-goal/tree/main/skills/grill
```

Use:

```text
$grill I want to ...
```

Claude Code:

```text
/grill I want to ...
```

`grill-before-goal` is a lightweight Agent Skill for turning fuzzy goals into strict, verifiable specs before implementation starts. The package name is `grill-before-goal`; the practical skill trigger remains `grill`.

It makes the agent enter a pre-execution interrogation mode: ask skeptical but economical follow-up questions, reject vague answers when they block execution, clarify goals, constraints, non-goals, success criteria, and definition of done, then write a Markdown source-of-truth spec.

## Behavior

Codex Plan mode is recommended for complex or risky work, but the skill also works in normal conversation.

In normal conversation, the skill prefers compact tables with recommended choices when that makes the next answer easier. It should ask the core execution-changing questions, then make explicit low-risk assumptions instead of interrogating every detail. In Plan mode, it can use freer staged questioning for deeper exploration.

## Manual Install

Codex:

```bash
mkdir -p ~/.codex/skills
cp -R skills/grill ~/.codex/skills/grill
```

Claude Code:

```bash
mkdir -p ~/.claude/skills
cp -R skills/grill ~/.claude/skills/grill
```

## Output

After the goal is clear enough, the skill writes a source-of-truth Markdown spec. If the current project already has `task_plan.md`, `findings.md`, and `progress.md`, it writes the final goal spec at the top of `task_plan.md`; otherwise it defaults to `GOAL_SPEC.md` unless you choose another path. The spec includes:

- goal
- user value
- context
- in scope and out of scope
- constraints
- assumptions
- strict acceptance criteria
- definition of done
- stop-and-ask conditions
- open questions

## License

MIT
