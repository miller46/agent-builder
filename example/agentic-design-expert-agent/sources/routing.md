# 2 - Routing

Routing introduces conditional logic into prompt chains. A triage layer examines the input and directs it down different processing paths based on its characteristics.

The router can be implemented as:
- An LLM classifier (e.g., "is this a billing question or a technical question?")
- A traditional ML classifier or embedding similarity check
- Deterministic code with rules/regex

This is how you avoid one-size-fits-all prompts. A customer support agent routes billing questions to a billing-specialized prompt and technical questions to a troubleshooting prompt. Each path can have its own system prompt, tools, and model.

**When to use it:** When your inputs vary significantly in type or complexity and benefit from specialized handling rather than a single generalist prompt.

**Key consideration:** The router is a single point of failure. If it misclassifies, the entire downstream path is wrong. Invest in making the routing decision reliable.
