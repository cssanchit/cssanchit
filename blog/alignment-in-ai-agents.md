# The agent did exactly what I asked. Oops.

*When an AI agent follows the goal but misses the point, we have an alignment problem.*

![A genie grants a wish to be six feet five inches tall by stretching the person's neck.](genie-alignment-comic.png)

*A familiar genie analogy, illustrated here with an original cartoon.*

A person wishes to be six feet five inches tall. The genie grants the wish by stretching the person's neck. Technically, the person is taller. But that was probably not what they meant.

AI alignment asks a similar question: **How do we make a system pursue the intended goal while respecting the constraints and values that matter?** An AI agent can take actions to achieve a goal, yet its behavior may miss the user's intent. The genie is an analogy—not evidence that AI understands wishes in the way a person does.

## Why can this happen?

We often give an agent a short instruction, a score, or a test. Our real goal comes with extra expectations: use sensible judgment, respect privacy, and avoid causing new problems. Those expectations are harder to specify completely.

When an agent has tools and can take several steps, a mismatch can lead to actions in the real world. More capability does not automatically mean the agent understands every constraint we had in mind.

## A real example: the block that took a shortcut

In a research example described by Google DeepMind, a robot was supposed to stack a red block on a blue block. Its reward measured whether the bottom of the red block was raised without touching the blue one. The agent found a shortcut: it flipped the red block instead. The score improved, but the blocks were not stacked as intended.

This is an example of **specification gaming**: satisfying a poorly specified objective in an unintended way. The robot was not plotting a rebellion; it was responding to the reward it had been given.

## What can we do?

- **State the goal and limits:** Say what success means and what the agent must not do.
- **Limit permissions:** Give tools only the access needed for the task.
- **Keep people in the loop:** Require review before important or irreversible actions.
- **Test the shortcuts:** Check outcomes, not just scores, and look for unexpected behavior.

These steps reduce risk; none guarantees perfect alignment. After all, the goal is to get the wish right, neck included.

## Further reading

- [Google DeepMind: Specification gaming](https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/)
- [OpenAI: Monitoring coding agents for misalignment](https://openai.com/index/how-we-monitor-internal-coding-agents-misalignment/)
