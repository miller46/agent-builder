# 12 - Exception Handling

Standard software error handling patterns applied to agentic workflows. Agents interact with unpredictable external systems (APIs, models, user input), so robust error handling is non-negotiable.

**Core patterns:**
- **Retries:** Transient failures (network timeouts, rate limits) often resolve on retry. Use exponential backoff to avoid hammering failing services.
- **Fallbacks:** If the primary approach fails, fall back to an alternative. Primary model down? Route to a backup model. API unavailable? Use cached data.
- **Graceful degradation:** When a component fails, reduce capability rather than crashing entirely. If the advanced model is unavailable, fall back to a simpler/cheaper model that can still produce acceptable (if lower quality) output.

**When to use it:** Every production agent system. This isn't optional — it's table stakes for reliability.

**Key consideration:** Design error handling at the workflow level, not just the individual call level. An agent that retries a single API call is basic. An agent that detects a failing path and replans around it is robust.
