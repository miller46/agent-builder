# 19 - Evaluation and Monitoring

Standard MLOps practices applied to agent systems. You can't improve what you don't measure.

**Quantitative metrics:**
- **Latency:** End-to-end response time and per-step latency. Identifies bottlenecks in multi-step workflows.
- **Cost:** Token usage and API costs per request. Essential for budgeting and optimization.
- **Success rate:** Task completion rate, error rate, fallback trigger rate. The most direct measure of whether your agent works.

**Qualitative assessment:**
- **LLM-as-judge:** Use a (typically stronger) LLM to evaluate the quality of agent outputs on dimensions like relevance, accuracy, helpfulness, and safety. Cheaper and faster than human evaluation, more nuanced than heuristic checks.

**When to use it:** Every production agent. Monitoring is not optional — agents are non-deterministic systems interacting with external services. Without observability, you're flying blind.

**Key consideration:** Build evaluation into your development loop, not just production monitoring. Use eval suites to catch regressions before deployment. Track metrics over time to detect drift.
