# Structured Outputs

### Introduction
Free text is easy to read and awkward to depend on. If the next step needs a field with a known type, make that shape part of the contract. This lesson defines the output you will accept as a Pydantic model and treats a validation failure as feedback for the model.

### Defining the Schema
Describe the result you will accept.

```python
from typing import Literal
from pydantic import BaseModel, Field


class TaskResult(BaseModel):
    status: Literal["complete", "blocked", "in_progress"]
    summary: str = Field(min_length=1)
    verified: bool
```

**Example**

A valid reply:

```json
{"status": "complete", "summary": "Release notes written", "verified": true}
```

An invalid reply, because `done` is not one of the allowed statuses:

```json
{"status": "done", "summary": "Release notes written", "verified": true}
```

### Parsing
Use `model_validate_json` rather than `json.loads` followed by validation.

```python
def parse_result(raw: str) -> TaskResult:
    return TaskResult.model_validate_json(raw)
```

This way malformed JSON, a missing field and a bad value all raise the same `ValidationError`, so you only handle one kind of failure.

### Repairing
A `ValidationError` tells you exactly what was wrong. Show that to the model and ask for a corrected reply.

```python
problems = "\n".join(
    f"- {'.'.join(map(str, e['loc']))}: {e['msg']}" for e in error.errors()
)
```

Send the model its own reply and the problem list, and ask for corrected JSON only.

### Bounding the Repair
A repair loop needs a limit just like any other loop.

```python
for _ in range(max_attempts):
    raw = client.chat(messages, max_tokens=512).content
    try:
        return parse_result(raw)
    except ValidationError as error:
        messages += [...]  # the reply, then the repair prompt
raise ValueError(f"No valid result after {max_attempts} attempts")
```

Invalid output should not turn into an open-ended conversation.

### Practice Exercises

* Open `modules/02-structured-outputs/exercise.py` and implement the model, the parser, the repair prompt and the bounded repair loop.
* Add a `files_changed` field of type `list[str]` and write a test for a reply that omits it.
* A reply with `status` set to `in_progress` and `verified` set to `true` is contradictory. Add a validator that rejects it.
* A schema catches the shape of a reply, not its truth. Write down one thing `verified: true` does not prove.

---
