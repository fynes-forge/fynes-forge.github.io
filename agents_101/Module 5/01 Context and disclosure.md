# Context and Disclosure

### Introduction
More context is not automatically better context. If every skill's instructions and references are loaded at startup, tokens are spent before the agent knows what it needs. On a small local model that costs quality as well as speed. This lesson loads the smallest useful thing first and the rest only when a skill is selected.

### Metadata First
Every skill has a name and a description in its frontmatter. That is enough to choose a skill, so build the catalogue from those alone.

```python
def build_catalogue(skills_dir):
    return "\n".join(
        f"{s['name']}: {s['description']}" for s in discover_skills(skills_dir)
    )
```

`discover_skills` reads only the frontmatter. Invalid skills are skipped, so one broken skill does not hide the others.

**Example**

```text
sql-sanity-check: Run conservative, read-only static checks on a SQL file...
workspace-inspector: Summarise a workspace directory's file layout and counts...
```

### Load on Selection
Once a skill is chosen, load its full instructions and its references. Nothing else.

```python
skill = load_skill(Path(match["path"]))
parts = [skill["instructions"]]
parts += [f"--- {path} ---\n{body}" for path, body in skill["references"].items()]
```

References outside the skill directory are never read, even through a symlink.

### Visible Truncation
Sometimes a skill is still too big. When text has to be shortened, make the cut visible.

```text
START--------------------------------------
[... 422 characters omitted ...]
----------------------------------------END
```

Keep both ends, say how much was removed and never exceed the limit. Silent clipping can remove the one instruction that changes the result, and the model has no way to know it happened.

### Characters Are Not Tokens
The truncation here counts characters because that is predictable and easy to test. Tokens are what the model actually pays for, and the two do not map one to one. Treat the limit as a safety net rather than a precise budget.

### Practice Exercises

* Open `modules/05-context-and-disclosure/exercise.py`, implement the three functions and run `TARGET=exercise uv run pytest modules/05-context-and-disclosure`.
* Measure the catalogue for the three bundled skills, then measure what loading all of them in full would cost.
* Change the truncation to keep only the start of the text. What kinds of instruction would you lose?
* Add a character limit to the catalogue itself. What should happen when there are too many skills?

---
