# Your First Skill

### Introduction
The fastest way to see why this course matters is to use a skill in the harness you already have. This lesson takes about ten minutes. You will install a small read-only skill, watch your harness pick it up and learn where each harness looks for skills.

### What You Are Installing
`workspace-inspector` gives an agent a read-only inventory of a directory. It is a folder with a `SKILL.md` and one script.

```text
workspace-inspector/
├── SKILL.md
└── scripts/
    └── inspect_dir.py
```

Read `scripts/inspect_dir.py` before you install it. It lists names and counts files and never opens file contents. Skills can run scripts, so reading one first is a habit worth building from the start.

### Where Each Harness Looks
Checked against each vendor's documentation in December 2026. Skill support is moving quickly, so confirm against the docs for the version you run.

| Harness | Project skills | Personal skills |
|---|---|---|
| GitHub Copilot | `.github/skills/`, `.claude/skills/`, `.agents/skills/` | `~/.copilot/skills/`, `~/.claude/skills/`, `~/.agents/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Cursor | `.cursor/skills/`, also reads `.claude/skills/` and `.codex/skills/` | `~/.cursor/skills/`, also `~/.claude/skills/` and `~/.codex/skills/` |
| OpenCode | `.opencode/skills/`, `.claude/skills/`, `.agents/skills/` | `~/.config/opencode/skills/` |

The Copilot and Codex rows come from the VS Code and GitHub Copilot documentation, and Cursor's from its skills documentation. OpenCode's come from community documentation, so check its own docs. The Copilot desktop app has not been verified separately. It should read the same directories as Copilot in VS Code, but confirm with `/skills` or the skills panel.

`.claude/skills/` is the widest overlap, since Claude Code, Copilot, Cursor and OpenCode all read it. Codex reads `.agents/skills/`. If you use both groups, keep one copy and symlink the other.

### Install
Copy the folder into the location your harness reads. For GitHub Copilot in a project:

```bash
cp -r starter-kit/skills/workspace-inspector /path/to/your-repo/.github/skills/
```

Swap `.github/skills/` for whichever location your harness reads. GitHub Copilot CLI also documents `copilot skill add` with a directory path.

### Check It Loaded
1. Open a session in the repo where you installed it. If your harness only scans for skills at startup, start a fresh session.
2. Ask: "Give me an overview of this repo's layout."
3. Watch for the agent loading the skill and running `inspect_dir.py`.

A successful run ends with a tree, then counts and a list of skipped folders, in this shape:

```text
modules/
├── 00-what-is-an-agent/
├── 01-the-prompt-loop/
└── conftest.py

Files: 1 | Directories: 2 (to depth 1)
Skipped: none
```

If the agent answers from its own exploration without running the script, the skill may not have loaded. Check the location, check that `name` in the frontmatter matches the folder name and check your harness's own skills list.

### If Your Harness Has No Skills
Paste the instructions from `SKILL.md` into your project's `AGENTS.md`, or the instructions file your tool reads. GitHub Copilot reads `.github/copilot-instructions.md`. You lose on-demand loading, since the text is always in context, but the instructions still apply.

### Limits
* Whether a harness triggers a skill depends on its description and the model behind it. Module 6 shows how to measure that.
* Skills can run scripts. Read `scripts/` before you copy a skill from anyone, including this course.
* One successful trigger proves it works once. It does not prove it triggers reliably.

### Practice Exercises

* Install `workspace-inspector` into your own project and run the check above.
* Ask for the same thing in three different ways and note which phrasings trigger the skill.
* Edit the `description` in the frontmatter so it no longer mentions directory layout, and see whether the trigger changes.
* Rename the folder so it no longer matches `name`, and see what your harness does.

---
