# 13 - Human In The Loop

Pause agent execution for human review and approval before critical actions. This keeps a human in control of high-stakes decisions while still automating the bulk of the work.

**Pattern:** Checkpoint -> Wait for approval -> Continue or Abort

Typical use cases:
- Before executing irreversible actions (sending emails, deploying code, making purchases)
- When confidence is low and the agent recognizes it needs human judgment
- For compliance/audit requirements where human sign-off is mandatory

**When to use it:** Any workflow where mistakes are costly, irreversible, or externally visible. The more consequential the action, the stronger the case for a human gate.

**Key consideration:** The approval UX matters. If approvals are too frequent or friction-heavy, humans rubber-stamp everything (defeating the purpose) or abandon the tool. Design approval points at meaningful decision boundaries, not at every step.
