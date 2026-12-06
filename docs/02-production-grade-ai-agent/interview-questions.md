# Interview Questions — Production-Grade AI Agent

## Requirements and scope

1. What tasks may the agent complete without a human?
2. Which actions require confirmation or approval?
3. What are the latency, availability, and safety objectives?
4. What is explicitly out of scope, and why?

## Architecture

5. Why separate the orchestrator, workflow engine, policy service, and tool gateway?
6. When should a step be a durable activity versus an in-process function call?
7. How do you store run state, checkpoints, and artifacts?
8. How does a run resume after a worker crash or deployment?
9. Why is the model gateway separate from the agent orchestrator?

## Capacity and performance

10. Estimate peak concurrent runs from daily volume and run duration.
11. How do tool calls and model calls fan out from a single run?
12. Where do queueing delays appear, and how do you bound them?
13. What changes at 10× runs, 10× tools, or 10× step count?

## Reliability

14. How do you prevent duplicate side effects after a timeout?
15. What happens if the approval service is unavailable?
16. How do you stop a runaway loop or an exhausted budget?
17. How do you recover a partially executed multi-step change?
18. What is the safe behavior when the model provider is unavailable?

## Security and authorization

19. How do you ensure the model cannot authorize its own tool calls?
20. How do you prevent cross-tenant and cross-environment actions?
21. Design an approval that is single-use and bound to the exact action.
22. How do you sandbox tool execution and restrict network access?
23. How do you handle prompt injection in logs, tickets, or tool output?
24. What should and should not be logged?

## Quality and operations

25. How do you evaluate whether the agent chose the right actions?
26. How do you test for unsafe behavior before release?
27. How do you measure task success, intervention rate, and cost per run?
28. How do you roll out a new planner model or policy safely?

## Senior-level extensions

29. Design multi-region recovery for in-flight runs.
30. Compare a durable workflow engine with an event-sourced orchestrator.
31. Design long-term memory without creating a poisoning or privacy risk.
32. Define an operating model for human approval at scale.
