# 3 - Parallelization

When a task decomposes into independent sub-tasks with no data dependencies between them, you can process them simultaneously rather than sequentially.

Examples: analyzing multiple documents at once, running the same prompt against several inputs, generating multiple candidate responses for later selection.

LangChain and LangGraph support parallel execution natively.

**Important distinction:** Python's `asyncio` provides concurrency (interleaving I/O waits), not true parallelism (simultaneous CPU execution). For LLM API calls this is fine since the bottleneck is network I/O, not CPU. You get near-linear speedup from concurrent API calls.

**When to use it:** Fan-out/fan-in patterns — split work, process independently, aggregate results. Only works when sub-tasks don't depend on each other's outputs.

**Key consideration:** Parallel calls multiply your API costs per unit time and can hit rate limits. Plan for throttling and error handling on individual branches.
