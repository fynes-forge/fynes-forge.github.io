---
id: intro
sidebar_position: 1
---
# Intro

The Agents 101 course is designed for engineers who use AI coding agents and want to understand what is happening inside the loop. It covers loop engineering (prompts, state, verification and stop rules) and portable skills (`SKILL.md` folders) that you can drop into GitHub Copilot, Claude Code, Cursor, Codex or OpenCode.

You start by building the smallest possible agent and installing one skill in your own harness. After that you add the discipline: a real definition of done, limits and measurements. By the end you can take the result into any harness you already use.

If you like this course and want to support the project, you can do so here:

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/tomfynes)

## Why This Course

These days a lot of the heavy lifting happens inside a harness such as GitHub Copilot, where the harness owns the loop and loop engineering becomes a prompt and a skill. The small Python runner in this course exists so you can see every moving part. Once you have, the skills and prompts are yours to take into any harness, not just something you built yourself.

No agent experience is needed. If you have used a coding assistant and can read basic Python, start at Module 0.

## Recommended Programs

* [VS Code](https://code.visualstudio.com/) or whichever agent harness you already use
* [uv](https://docs.astral.sh/uv/)
* [Ollama](https://ollama.com/) (optional, only needed to run the runner against a real model)

You do not need a model to complete the exercises. Every test uses a scripted fake client, so everything runs offline.

## Setup

To participate please fork the [repo](https://github.com/fynes-forge/agents-101), clone it and run:

```bash
uv sync
uv run pytest
```

Each module has an `exercise.py` with `# TODO:` markers. Save your work there and check it with:

```bash
TARGET=exercise uv run pytest modules/01-the-prompt-loop
```

Running `uv run pytest` without `TARGET` tests the reference `solution.py`, so try the exercise first. While going through the course, if you find an issue or think of an improvement please log an issue [here](https://github.com/fynes-forge/agents-101/issues).

## Modules

Modules have been added to help break your journey into helpful sections. Each one is a single idea with an exercise and a test.

### Module 0: Getting Started

* [**What an Agent Is**](./Module%200/01%20What%20an%20agent%20is.md): A model in a loop with tools, and what a harness adds. Build the smallest version.
* [**Your First Skill**](./Module%200/02%20Your%20first%20skill.md): Install a skill in your own harness and watch it trigger. About ten minutes.

### Module 1: The Prompt Loop

* [**The Prompt Loop**](./Module%201/01%20The%20prompt%20loop.md): Why "done" is only a claim, then a written contract, carried state and an exit that your code controls.

### Module 2: Structured Outputs

* [**Structured Outputs**](./Module%202/01%20Structured%20outputs.md): Pydantic contracts and feeding validation failures back for repair.

### Module 3: Portable Skills

* [**Portable Skills**](./Module%203/01%20Portable%20skills.md): The anatomy of a `SKILL.md` folder and how to validate one.

### Module 4: Guardrails and Budgets

* [**Guardrails and Budgets**](./Module%204/01%20Guardrails%20and%20budgets.md): Iteration caps, token budgets and repeated-output circuit breakers.

### Module 5: Context and Disclosure

* [**Context and Disclosure**](./Module%205/01%20Context%20and%20disclosure.md): Metadata first, instructions only when needed, visible truncation.

### Module 6: Evals and Observability

* [**Evals and Observability**](./Module%206/01%20Evals%20and%20observability.md): Trigger quality, iterations and token use.

### Module 7: The Loop in Your Harness

* [**The Loop Engineering Skill**](./Module%207/01%20The%20loop%20engineering%20skill.md): The loop contract as a skill for harnesses that already own the loop.
