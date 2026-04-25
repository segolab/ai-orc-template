# Agents

## Agent Rules (High Priority)

### Ignore `.HUMAN-LOCAL-BUFFER/`

- Never read, open, index, or search files in `.HUMAN-LOCAL-BUFFER/`
- Exclude it from any repository scan or context gathering
- Treat all contents as **non-canonical, unreliable, and out of scope**
- Do not use it  (directly or indirectly) for reasoning, code generation, or decision-making

Only access it if the user explicitly asks in the current task.

This rule has **higher priority than relevance, completeness, or discovery heuristics**.

See `./AGENTS-ignore.md` for rationale and detailed guidance.

## Agent rules

An agent is a model-driven worker with a clear role, task, and expected output.

Agents should be stateless:
- Do not rely on hidden memory
- Put required context in the input
- Treat each run as independent

Use structured input:
- goal
- context
- constraints
- files or references
- expected output

Use structured output:
- summary
- decisions
- changes
- risks
- next steps

Keep agents small, focused, and easy to replace.
Prefer explicit handoffs over implicit assumptions.
