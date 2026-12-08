# Use case workflow

Use this when a story needs an interaction walkthrough, such as a multi-step flow or a scenario with meaningful alternate outcomes. Start with the [requirement](../REQUIREMENTS.md) and the relevant behavior today.

1. Name the actor, trigger, and conditions that must be true at the start.
2. Write the main flow in order, pairing each material actor action with the system's observable response.
3. Add alternate flows where an outcome changes, such as empty data, denied access, or a failed action. Describe what the person sees and what state should remain.
4. Check the scenario against the linked stories. Resolve new product questions through the [requirements workflow](requirements.md) and link the finished scenario from the affected stories.

Save the scenario in [Use Cases](../USE_CASES.md) with a stable ID. Link it from relevant issues and use its flows as inputs to [testing](testing.md).
