# Harness Design Skills

Two agent skills for personal assistants and other long-lived agents. They use the host project's entry points, evaluation tools, and conventions.

- [`clean-harness`](skills/clean-harness/SKILL.md) pursues a 50% reduction in maintained code while preserving supported behavior, simplifying prompts, and exposing how model requests are assembled.
- [`improve-harness-design`](skills/improve-harness-design/SKILL.md) uses measured failures to drive redesigns of the agent loop, context, memory, proactive behavior, or durable execution. It tests each replacement on representative and held-out tasks.

## Use a skill

Copy the chosen folder from `skills/` into your coding agent's skill directory. Open the harness project and invoke the skill by name. Choose a scope and tell the agent which behavior must be preserved. For sustained work, use the persistent goal example in the skill if your agent supports it.

Keep project-specific paths, commands, and evaluation fixtures in the host repository's instructions so the same skill can run across projects.
