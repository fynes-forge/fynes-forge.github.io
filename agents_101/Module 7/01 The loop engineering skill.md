# The Loop Engineering Skill

### Introduction
Until now your code has owned the loop. In a harness such as GitHub Copilot, the harness runs the loop and your influence is the prompt and the skills it loads. This lesson packages everything from Modules 1 to 4 as a skill, `loop-engineering`, so the agent applies the same discipline inside a loop it does not control. If you have not installed a skill yet, do [Your First Skill](../Module%200/02%20Your%20first%20skill.md) first.

### What the Skill Does
The skill asks the agent to do four things.

1. Write a contract to `.loop/contract.md`: the goal, runnable acceptance checks, limits and what is out of scope.
2. Keep state in `.loop/state.json`, one entry per pass.
3. Run every acceptance check on every pass and log the evidence.
4. Finish with an explicit exit tag, and only claim completion when every check passed.

If the user has not supplied a runnable check, the skill tells the agent to ask for one before starting. An acceptance check that can be satisfied by editing it is not a check.

### The State Script
`scripts/loop_state.py` is the harness version of the bounded `while` loop. It uses only the standard library.

```bash
python scripts/loop_state.py init --max-passes 5
python scripts/loop_state.py log --step "fixed the parser" --result fail --evidence "test_parse: KeyError"
python scripts/loop_state.py status
```

`status` prints a verdict and exits with 0 to continue or 2 to stop.

| Verdict | Meaning |
|---|---|
| `continue` | Keep going. |
| `ready-to-verify` | The last pass succeeded. Run the verification gate before claiming completion. |
| `stop-stuck` | The same failure appeared on consecutive passes. |
| `stop-max-passes` | The pass limit was reached. |

Once a stop verdict is reached, `log` refuses to record more passes. The agent is meant to stop and report, not to start a new loop to get around the limit.

### The Exit
A finished run ends with exactly one tag on its own last line.

```text
<exit_status>COMPLETE</exit_status>
<exit_status>STOPPED</exit_status>
```

`COMPLETE` means every acceptance check passed in the latest pass, with the evidence listed. `STOPPED` means a limit was hit and the work is not done. A budget is a ceiling, not a target.

### What the Script Cannot Do
`loop_state.py` records what the agent tells it. It cannot stop an agent that ignores the skill or logs a pass it did not earn. That is why the acceptance checks have to be commands that can actually fail, and why you should read the evidence rather than the summary.

### Install and Check
Validate it, then copy it to the location your harness reads (see the table in Module 0).

```bash
uv run python -c "
import sys; sys.path.insert(0, 'starter-kit')
from pathlib import Path
from runner.skill_loader import validate_skill_dir
print(validate_skill_dir(Path('starter-kit/skills/loop-engineering')) or 'valid')"

cp -r starter-kit/skills/loop-engineering /path/to/your-repo/.github/skills/
```

Then ask for something its description should trigger, such as "fix the failing tests and keep going until they pass". Watch for the agent writing `.loop/contract.md` and running `loop_state.py`. If it does not, check the skill location and that `name` matches the folder. Scripts need `python` on the path, and your harness may ask you to approve the command.

If your harness has no skills, paste `references/loop-contract.md` into `AGENTS.md` instead. You lose the state script and on-demand loading, but the contract and the exit rule still apply.

### Practice Exercises

* Run the three `loop_state.py` commands by hand against a temporary directory. Log two identical failures and watch it return `stop-stuck`.
* Read `starter-kit/skills/loop-engineering/SKILL.md` and `references/verify-and-exit.md`. Which rule in each corresponds to a check in Module 1 or Module 4?
* Write an acceptance check for a task you do at work that fails when the task is incomplete.
* Edit the skill to add a rule of your own, then run `uv run pytest starter-kit/tests/test_portability.py` to confirm it is still portable.
* Give your harness a real task with a failing test, with and without the skill installed. Note the passes used and whether the claimed result was verified.

---
