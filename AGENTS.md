# Agents

An agent is a model-driven worker with a clear role, task, and expected output.

Agents should be stateless:
- Do not rely on hidden memory.
- Put required context in the input.
- Treat each run as independent.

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
