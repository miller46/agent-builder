# 9 - Learning Adaptation

Learning adaptation is self-referential improvement toward a goal across sessions. Unlike memory management (which stores and retrieves facts), learning adaptation means the agent changes its behavior based on accumulated experience.

This can manifest as:
- Updating its own prompts or strategies based on what worked and what didn't
- Adjusting tool selection preferences based on past success rates
- Refining its planning approach based on prior plan outcomes

This is the pattern that moves an agent from "stateless tool" to something that genuinely gets better at its job over time.

**Key consideration:** This is one of the hardest patterns to implement reliably. The agent needs a clear signal of what "better" means (evaluation metrics, user feedback, task success/failure) and a mechanism to translate that signal into behavioral change without catastrophic forgetting or drift.
