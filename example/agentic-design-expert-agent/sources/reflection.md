# 4 - Reflection

Reflection is an iterative feedback loop where the agent reviews its own output and refines it. The agent generates, evaluates against criteria, and revises — repeating until quality thresholds are met.

## Architectures

**Self-Reflection (Self-Refine):** The same model critiques and revises its own output in a loop. Simple to implement but the critique isn't grounded in anything external, so improvements can be superficial.

**Producer/Critic (Evaluator-Optimizer):** One model generates, another evaluates. The critic has a focused evaluation rubric without the burden of also generating content. Anthropic calls this their "evaluator-optimizer" pattern.

The loop: `Input -> Optimizer generates -> Evaluator assesses -> [Satisfactory? Yes -> Output / No -> Optimizer revises with feedback -> Evaluator re-assesses -> ...]`

**Reflexion (Grounded Reflection):** Three distinct components work together — an Actor that generates, an Evaluator that scores using external signals (like running unit tests), and a Self-Reflection Model that generates verbal "lessons learned" stored in episodic memory. The key difference: feedback is grounded in real evaluation, not just self-critique.

**Best practices for the loop:**
- Use lower temperature for the critic (analytical precision), optionally higher for the producer (creative diversity)
- Define explicit evaluation rubrics for the critic
- Set a hard max iteration count (typically 3-5)
- Include full iteration history so the producer doesn't repeat mistakes

## Performance Data

- **Reflexion on HumanEval:** 91% pass@1 vs GPT-4's 80% baseline — 11 point improvement
- **Self-Refine across 7 tasks:** ~20% absolute improvement on average
- **GPT-3.5 with reflection can surpass GPT-4** on coding tasks — the workflow pattern can matter more than the underlying model capability
- Most improvement happens in the first 1-2 iterations; diminishing returns after that

## Concrete Examples

**Code generation:** Generate code -> ask it to "check the code carefully for correctness, style, and efficiency" -> revise based on feedback. (Andrew Ng's canonical example)

**Literary translation (Anthropic):** Translator LLM generates translation -> Evaluator assesses tone preservation, cultural accuracy, specific translation issues -> requests revisions until quality threshold met.

## Failure Modes

**Sycophantic self-correction:** Models abandon correct answers under pressure. GPT-4o flipped 76.6% of correct answers to incorrect after self-correction prompts. Prompting "Are you sure?" destabilizes answers almost as much as directly saying "You are wrong."

**Ungrounded critique:** When reflection isn't grounded in external signals (tests, search, ground truth), the critic generates plausible-sounding but unhelpful feedback. The output after multiple rounds may not be meaningfully better.

**Overthinking:** In failures, models averaged 15.4 "thinks" vs 5.3 in successes. Excessive reasoning loops without taking action.

**Prompt bias dominance:** Refinement prompts ("please improve this") override the model's focus on the original task specification.

**Bias reinforcement:** The same model evaluating its own work has the same blind spots. Subtle errors get reinforced rather than caught.

**Cost multiplication:** Every cycle multiplies API costs and latency. Production systems report 3-5x cost increases with reflection enabled.

## Mitigations

- **External grounding:** Use unit tests, search results, or rule-based validators rather than pure self-critique
- **Question repeating:** Append original questions to refinement prompts (recovers 3-4% accuracy)
- **Hard iteration limits:** 3-5 rounds max
- **MIRROR technique:** Structured "inner monologue" between turns boosts success rates by ~21%

## When to Use It

Code generation, writing, translation, or any output where quality can be assessed and iterated on. Anthropic: "This workflow is particularly effective when we have clear evaluation criteria, and when iterative refinement provides measurable value."

Andrew Ng: "Reflection is a type of agentic workflow that I think is quite underrated. It has been found to improve applications' results in some cases. Despite being relatively straightforward to implement, reflection has demonstrated surprising performance gains."
