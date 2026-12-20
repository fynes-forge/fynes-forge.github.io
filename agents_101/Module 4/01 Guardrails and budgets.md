# Guardrails and Budgets

### Introduction
A loop with no limits is a retry mechanism with no stopping rule. A good model can still repeat itself, misread the task or spend more time and tokens than the work is worth. This lesson sets three limits before the run starts and returns a reason whenever one of them stops the run.

### The Three Limits
* **Iteration cap**: the maximum number of passes.
* **Token budget**: the maximum total tokens across the whole run.
* **Repeat threshold**: how many times the same output may appear before the loop gives up.

Reject nonsense limits up front.

```python
def __post_init__(self):
    if min(self.max_iterations, self.token_budget, self.stuck_threshold) < 1:
        raise ValueError("all limits must be at least 1")
```

### Returning a Reason
A stop is only useful if the caller can tell why it happened.

| Status | Meaning |
|---|---|
| `complete` | Verified. The only success. |
| `verification_failed` | The model claimed it was done and the check disagreed. The loop continues. |
| `stuck` | The same output appeared too many times. |
| `token_budget_exceeded` | The total tokens passed the budget. |
| `max_iterations` | The loop ran out of passes. |

Only `complete` means the work is done. The other stops mean the work is not done and you now know why.

### Unknown Usage
Providers do not always report token counts. Ollama, for example, can leave out `prompt_eval_count` when it reuses a cached prompt. When usage is unknown, the guard treats it as unknown.

```python
if tokens is not None and tokens >= self.token_budget:
    return "token_budget_exceeded"
```

It does not guess a number. When usage is missing the iteration cap is what protects you.

### Detecting Repeats
The stuck check compares whitespace-normalised output.

```python
key = " ".join(output.split())
self._seen[key] = self._seen.get(key, 0) + 1
if self._seen[key] >= self.stuck_threshold:
    return "stuck"
```

This is a blunt signal. It catches a model repeating itself exactly, and it will not catch one that loops with slightly different wording.

**Example**

With a threshold of 2, `"same thing"` followed by `"same   thing"` trips the breaker on the second pass, because the spacing differs but the normalised text does not.

### Practice Exercises

* Open `modules/04-guardrails-and-budgets/exercise.py`, implement `Guard` and run `TARGET=exercise uv run pytest modules/04-guardrails-and-budgets`.
* Add a wall-clock limit in seconds. Where should the clock start?
* Make the stuck check treat two replies that differ only by a trailing number as the same.
* Read `starter-kit/runner/loop.py` and find where the same rules are applied inside the real loop.

---
