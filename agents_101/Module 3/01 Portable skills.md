# Portable Skills

### Introduction
A skill should describe a capability, not the product that happens to load it. Keep it as a plain directory and it moves between GitHub Copilot, Claude Code, Cursor, Codex, OpenCode and the runner in this course without edits.

### Anatomy of a Skill
A skill is a directory with a `SKILL.md` file. Scripts and references are optional.

```text
sample-skill/
├── SKILL.md
├── scripts/
│   └── check.py
└── references/
```

`SKILL.md` starts with YAML frontmatter and then Markdown instructions.

```markdown
---
name: sample-skill
description: Report the byte and line counts of a supplied text file. Use it when asked how big a text file is.
---

# Sample skill

## Steps

1. Confirm a file path was supplied.
2. Run `python scripts/check.py path/to/file.txt`.
3. Report the printed values as they are.
```

### Naming and Description
The rules are small but strict.

* `name` uses only lowercase letters, numbers and hyphens, with no leading, trailing or doubled hyphens, and is at most 64 characters.
* `name` matches the directory name. If it does not, some harnesses will not load the skill.
* `description` is 20 to 1024 characters and says what the skill does and when to use it.

The description is how an agent decides whether to use the skill, so write it as a trigger as well as a summary.

### Validating a Skill
Check a bundle before you hand it to a harness.

```python
from pathlib import Path
from runner.skill_loader import validate_skill_dir

problems = validate_skill_dir(Path("sample-skill"))
print(problems or "valid")
```

The validator checks the frontmatter, the naming rules and that every `scripts/` or `references/` path mentioned in the instructions exists inside the skill directory. It returns a list of problems, and an empty list means the bundle is valid.

**Example**

Delete `scripts/check.py` and validate again. The instructions still mention it, so the validator reports `referenced file does not exist: scripts/check.py`.

### Practice Exercises

* Open `modules/03-portable-skill-md/exercise.py` and complete `make_skill` and `validate`, then run `TARGET=exercise uv run pytest modules/03-portable-skill-md`.
* Build a skill that counts `TODO` comments in a file, with a short script and clear steps.
* Give a skill an invalid name such as `Bad_Name` and read the error.
* Read `sample-skill/scripts/check.py` before running it. A skill's script only runs when you choose to run it.

---
