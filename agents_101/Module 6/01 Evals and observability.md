# Evals and Observability

### Introduction
A workflow that works in three demos is not necessarily reliable. You need repeatable cases and numbers that show where it succeeds and where it falls over. This lesson measures three things: whether the right skill was picked, how much work the loop did and what it cost.

### Trigger Accuracy
For each case you know which skills should trigger and which actually did. Three numbers describe the gap.

* **Precision**: of the skills that triggered, how many should have?
* **Recall**: of the skills that should have triggered, how many did?
* **F1**: the harmonic mean of the two.

**Example**

A case expects `a`, and both `a` and `b` triggered. One of the two triggered skills was right, so precision is 0.5. The one expected skill did trigger, so recall is 1.0. F1 is about 0.67.

### Edge Cases
Define them before they surprise you.

* Nothing expected and nothing triggered is a perfect score.
* Nothing expected but something triggered scores zero.
* An expected skill that never triggered lowers recall and leaves precision alone.

### Evaluating a Set
`evaluate` runs every case and reports the averages, the mean iterations and the total tokens.

```python
report = evaluate(cases, select_skill, run_case)
# {"cases": 3, "f1": 0.67, "mean_iterations": 2.0,
#  "total_tokens": 30, "misses": [...]}
```

It also lists each miss with its false positives and false negatives. Read those rather than trusting one aggregate score.

### Cost
Token counts come from the provider. If any case is missing them, the total is reported as `None`, not as a smaller number. For live tracking against a local model, see [ollama-usage](https://github.com/fynes-forge/ollama-usage) and the post [There's No Bill, But You Should Still Track Your Tokens](https://fynesforge.dev/blog/track-token-usage-local-models).

### Practice Exercises

* Open `modules/06-evals-and-observability/exercise.py`, implement both functions and run `TARGET=exercise uv run pytest modules/06-evals-and-observability`.
* Write ten cases for the three bundled skills, including at least two where nothing should trigger.
* Add a case that exposes a false negative in the naive keyword selector from `test_evals.py`.
* Add per-skill precision to the report. Which skill is the weakest?

---
