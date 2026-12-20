# The Prompt Loop

### Introduction
A loop does not make a model reliable. What helps is the contract you hand it on every pass: what needs doing, what is already known, what counts as evidence and how it says it is finished. This lesson builds that contract as a template and wraps a small loop around it.

### When Done Is Not Done
If you have used a coding agent for long, this pattern will look familiar. It is an illustration rather than a transcript.

```text
You:    Fix the failing test in test_parser.py.
Agent:  I've updated parse() to handle empty input. All tests now pass.
You:    (run the tests)  1 failed, 8 passed
```

The agent was not lying. It produced a confident summary, and a confident summary is just text. Nothing in the loop checked it. The rest of this module closes that gap.

### The Contract
A usable loop prompt has four parts: the goal, the current state, the verification rules and an exit signal.

```text
Goal: {{goal}}

Current state:
{{state}}

Verification (all must hold before you finish):
{{verification}}

End every reply with exactly one tag on its own line:

<exit_status>COMPLETE</exit_status>   only when every verification item is met
<exit_status>CONTINUE</exit_status>   otherwise
```

**Example**

Fill the template for a release notes task:

```python
prompt = build_prompt(
    goal="Write release notes for v1.4",
    state="Nothing done yet.",
    verification=["Every merged PR is listed", "Breaking changes are called out"],
)
```

`build_prompt` rejects empty fields. A contract with a blank in it is not a contract.

### Carrying State
Each pass needs to know what has already happened. The simplest approach is a text log that grows by one line per step.

```python
def next_state(state: str, reply: str) -> str:
    step = state.count("Step ") + 1
    summary = reply.strip().splitlines()[0]
    return f"{state}\nStep {step}: {summary}"
```

The state is appended to, not rewritten. That keeps the history honest, but it also means the log grows, which Module 5 deals with.

### Who Decides Done
The model can claim `COMPLETE`. Your code decides whether that claim is true.

```python
tags = EXIT.findall(reply)
if tags and tags[-1] == "COMPLETE" and checker(reply):
    return {"status": "complete", ...}
```

Two details matter here. The loop reads the last exit tag in the reply, so a model that quotes the instructions back does not end the run by accident. And `checker` is ordinary application code: run the tests, inspect the file, compare the output.

### Setting a Limit
Every loop needs a ceiling. `max_iterations` guarantees the run ends even when the model never converges.

**Example**

A run that goes wrong and then recovers:

* Pass 1: the model reports progress and says `CONTINUE`. The state log gets a line.
* Pass 2: the model says `COMPLETE` but the checker fails. The claim is ignored and the loop goes again.
* Pass 3: the model says `COMPLETE` and the checker passes. The run returns `complete`.

If pass 3 never arrives, the loop returns `max_iterations` and says so. It does not pretend the work is done.

### Practice Exercises

* Open `modules/01-the-prompt-loop/exercise.py` and complete the `# TODO:` markers, then run `TARGET=exercise uv run pytest modules/01-the-prompt-loop`.
* Change the checker so a `COMPLETE` reply must also mention a file name, and add a test for it.
* Make `next_state` keep only the last five steps. What does the model lose?
* Remove the "last tag wins" rule and write a test that shows the bug it prevents.

---
