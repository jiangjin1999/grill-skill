# Grill Skill

`grill` is a lightweight Agent Skill for turning fuzzy goals into strict, verifiable specs before implementation starts.

It makes the agent enter a pre-execution interrogation mode: ask skeptical follow-up questions, reject vague answers, clarify goals, constraints, non-goals, success criteria, and definition of done, then write a Markdown source-of-truth spec.

## Use

Codex:

```text
$grill I want to build ...
```

Claude Code:

```text
/grill I want to build ...
```

Plan mode is recommended for complex or risky work, but the skill also works in normal conversation.

## Install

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

From Codex, you can also install from the GitHub path once this repository is published:

```text
$skill-installer install https://github.com/jiangjin1999/grill-skill/tree/main/skills/grill
```

## Output

By default, the skill writes `GOAL_SPEC.md` in the current project directory after the goal is clear enough. The spec includes:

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
