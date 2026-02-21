# 16 - Resource-Aware Optimization

Routing with cost-awareness. Not every request needs the most powerful (and expensive) model. Route simple tasks to cheap/fast models and reserve expensive models for complex tasks.

**Implementation:** Combine the routing pattern (chapter 2) with a cost/complexity classifier. Assess input difficulty, then select the appropriate model tier:
- Simple factual lookups -> small, fast model
- Routine classification -> medium model
- Complex reasoning, nuanced generation -> large, capable model

This is how you keep API costs manageable at scale without sacrificing quality where it matters.

**When to use it:** Any production system processing high volumes of varied-complexity requests. The cost savings compound significantly at scale.

**Key consideration:** The classifier that decides "simple vs. complex" must be cheap and fast itself — otherwise you've just added cost without saving any. Misclassification (sending a hard task to a weak model) degrades user experience, so err toward the stronger model when uncertain.
