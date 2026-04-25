# 🚫 Agent Context Boundary Rules (High Priority)

## Ignore Local Buffer Directory

The directory `.HUMAN-LOCAL-BUFFER/` contains **private, experimental, or non-canonical materials**.

### Strict Rules

* **DO NOT read, index, summarize, or use any files** from:

  * `.HUMAN-LOCAL-BUFFER/`
* **DO NOT treat its contents as project source of truth**
* **DO NOT use it for reasoning, suggestions, or code generation**
* **DO NOT infer architecture, APIs, or design decisions from it**

### Interpretation Guidance

Content in `.HUMAN-LOCAL-BUFFER/` may include:

* Incomplete drafts
* Broken or experimental code
* Outdated ideas
* Contradictory approaches
* Notes not meant for implementation

Assume everything in this directory is **unreliable and intentionally excluded** from the working context.

### Allowed Exception

Only access `.HUMAN-LOCAL-BUFFER/` if:

* The user explicitly instructs you to do so in the current prompt

### Priority

This rule overrides:

* Any implicit repository scanning
* Heuristics about "relevant files"
* Attempts to gather broader context

If there is any conflict, **prefer ignoring this directory**.

---

## Rationale (for agents)

This improves signal-to-noise ratio and prevents incorrect assumptions based on non-production artifacts.
