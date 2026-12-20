# What an Agent Is

### Introduction
If you have only chatted with an AI assistant, an agent can feel like magic. It is not. An agent is a model in a loop with tools. This lesson names the parts, shows the loop in a few lines and explains what a harness such as GitHub Copilot adds. Everything else in the course builds on it.

### The Parts
* **Model**: reads text and produces text. It cannot touch your files or run anything by itself.
* **Tools**: functions your code can run, such as reading a file, editing a file or running a command.
* **Context**: everything the model can see on this step, including the task, earlier replies and tool results.
* **Loop**: the code that connects them. It asks the model what to do, runs the tool the model picked, shows the model the result and repeats.

The model only ever proposes. The loop is what acts.

### The Loop
Here is the whole idea.

```text
messages = [system_instructions, task]
for step in range(max_steps):
    reply = model(messages)
    if reply is a final answer:
        return reply
    result = run_tool(reply)
    messages += [reply, result]
```

**Example**

Asked "what is 2 plus 3?" with an `add` tool, a run looks like this:

* Step 1: the model replies `{"tool": "add", "args": {"a": 2, "b": 3}}`. The loop runs `add` and sends back `5`.
* Step 2: the model replies `{"final": "5"}`. The loop returns it.

Notice what the loop does when something goes wrong. A reply that is not valid JSON, a tool that does not exist and a tool that raises an error are all reported back to the model as the next message. They do not crash the run, and the model gets a chance to correct itself.

### What a Harness Adds
GitHub Copilot, Claude Code, Cursor, Codex and OpenCode are harnesses. Each one is this loop with a lot of work around it:

* a large set of ready-made tools for reading and editing files and running commands
* management of context so it does not overflow
* permission prompts before anything risky
* loading of skills and project instructions

What a harness does not give you is a definition of done. It will happily keep going, or announce that it has finished, whether or not the work is correct. That gap is what this course is about.

### Where Agents Go Wrong
Almost every failure is one of a few kinds, and each has a module.

| Failure | Module |
|---|---|
| The agent says it is finished and it is not | Module 1 |
| The reply has the wrong shape for the next step | Module 2 |
| Instructions are not reusable between tools | Module 3 |
| The run repeats itself or spends far too much | Module 4 |
| Too much, or the wrong, context is loaded | Module 5 |
| You cannot tell whether any of it works | Module 6 |

### Practice Exercises

* Open `modules/00-what-is-an-agent/exercise.py` and complete `instructions` and `run_agent`, then run `TARGET=exercise uv run pytest modules/00-what-is-an-agent`.
* Add a third tool of your own, such as one that reads a file, and write a test that uses it.
* The loop hands tool output straight back to the model. What would go wrong if a tool returned a million characters?
* Change `max_steps` to 1 and see which of the tests fail. What does that tell you about why the limit exists?

---
