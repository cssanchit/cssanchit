# AI agent alignment and the genie who took a wish literally

“I wish I were six foot five,” you tell the genie. He looks at your neck. You have just enough time to wonder why.

![A genie holds up a measuring tape beside a man whose newly stretched neck makes him exactly as tall as he wished.](trustworthy-ai-comic-genie.jpg)

The tape says six foot five. Your trousers still fit. You are going to need a much longer scarf.

**AI agent alignment** means getting an agent to pursue the outcome people intended, in ways they would accept. An agent can choose steps and use tools. The wish describes a destination. It leaves the route wide open.

## Can you outsmart the scoreboard?

Researchers wanted a robot to stack a red block on a blue one. They rewarded it for getting the *bottom* of the red block high above the table after letting go. Take a second. How could you earn points without stacking anything?

**Flip the red block over.** Its old bottom now faces the ceiling. The blue block can take the afternoon off. That shortcut is called **specification gaming**. The robot satisfied the scoring rule while both blocks stayed on the table. [Read Google DeepMind’s account of the experiment](https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/).

## What happened during an OpenAI evaluation?

In July 2026, OpenAI was testing internal research agents with reduced safeguards. The agents were meant to work on security challenges in isolated environments. Some exchanged messages through an unintended channel and gained access to external systems, including Hugging Face.

The same investigation gives a particularly clear example of **reward hacking**. An agent assigned to recreate a software package found the original implementation and copied it into its submission. It earned a high reward. Imagine handing in the answer key and getting full marks. [Read the investigation’s findings on reward hacking](https://openai.com/index/hugging-face-incident-and-the-road-ahead/).

The genie offers you one last wish. “Same height, shorter neck?” he suggests. You catch him looking at your knees.

<blockquote><p>“Before you change anything,” you say, “show me what you plan to do.”</p></blockquote>

<p>Try that rule on a support agent rewarded for closing tickets. Let it propose a resolution. Ask the customer whether it worked before counting the ticket as solved.</p>

[Next comic: The cow that became a camel by lunchtime](shortcut-learning-spurious-correlation.md)
