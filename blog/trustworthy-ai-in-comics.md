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

## 3. What if one AI could repair another?

![One robot writes the same squiggle on a looping scroll while another inspects its internal gears.](trustworthy-ai-comic-robot.jpg)

The little robot keeps writing the same line. The other robot opens its side panel for a look.

Here’s a possible future direction. **Give a powerful AI access to a smaller model’s weights, and ask it to change some of those numbers directly.** The hope is that it can fix a specific behaviour without retraining the smaller model.

In an early experiment, a larger language model edited the weights of Qwen3.5-0.8B. The smaller model got stuck repeating itself less often on the math test. The open question is when a fix like this works and what else it changes. [Read the research](https://rikiyat.github.io/blog/weight-space-programming/)

[Read more about weight-space programming](weight-space-programming.md)

---

The next time an AI system looks impressive, ask three questions. **What goal did we give it? What did we measure? Could a targeted edit fix the behaviour?**
