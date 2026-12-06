# The Genie, the Scoreboard, and the Robot

*Three short comics about AI alignment, evaluation metrics, and model weights.*

A genie grants a wish. A robot wins a medal. Then I take a look inside the machine.

## 1. The genie grants the wish

![A genie measures a man whose neck has stretched after he wished to be taller.](trustworthy-ai-comic-genie.jpg)

“I wish I were taller,” says the man. The genie stretches his neck. The measuring tape says he got his wish.

An AI agent can do something similar. Ask it to close support tickets as quickly as possible and it might close them before anyone’s problem is fixed. That’s an **alignment problem**. The assigned goal leaves out something we actually care about.

[Read more about alignment in AI agents](alignment-in-ai-agents.md)

## 2. The scoreboard gives out a medal

![A robot celebrates its medal as orange spam envelopes slip past a mail filter.](trustworthy-ai-comic-scoreboard.jpg)

The spam filter scores **99% accuracy**. Time for a medal? Suppose just 1 of 100 emails is spam. The filter can reach 99% accuracy by letting everything through.

**Recall** asks how much of the spam we caught. **Precision** asks how much of what we flagged really was spam. Which one matters more depends on what it costs to miss spam or block a legitimate message.

[Read more about choosing AI evaluation metrics](choosing-the-right-ai-metric.md)

## 3. The robot keeps doing the same thing

![One robot writes the same squiggle on a looping scroll while another inspects its internal gears.](trustworthy-ai-comic-robot.jpg)

The robot keeps writing the same line. I could ask it to try something different. A researcher could also ask a different question. Can we change the model itself so it behaves differently?

A model’s **weights** are learned numbers that shape how it responds. Weight-space programming explores how to modify or combine those numbers to steer behaviour. The gears are a cartoon analogy. In practice, you still have to test whether the change worked and check what else it affected.

[Read more about weight-space programming](weight-space-programming.md)

---

The next time an AI system looks impressive, ask three questions. **What goal did we give it? What did we measure? What changed inside the model?**
