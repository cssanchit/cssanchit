# Trustworthy AI in Comics

## 1. The genie grants the wish

![A genie measures a man whose neck has stretched after he wished to be taller.](trustworthy-ai-comic-genie.jpg)

“I wish I were taller,” says the man. The genie stretches his neck. The measuring tape says he got his wish.

An AI agent can do something similar. Ask it to close support tickets as quickly as possible and it might close them before anyone’s problem is fixed. That’s an **alignment problem**. The assigned goal leaves out something we actually care about.

[Read more about alignment in AI agents](alignment-in-ai-agents.md)

## 2. The cow that became a camel by lunchtime

![A cow stands on sand and a camel grazes on grass. A robot holds earlier photos of a camel on sand and a cow on grass.](trustworthy-ai-comic-camel.jpg)

Daisy the cow steps onto the sand. The robot photographer files her picture under “Camels.” Daisy would like a word. There are two ways to ace a test full of camels on sand and cows on grass. Which one did the robot learn?

[Try the background-swap puzzle](shortcut-learning-spurious-correlation.md)

## 3. The résumé that gave itself first prize

![A grinning résumé pins a gold ribbon to itself while a robot reviewer pauses with its pencil in midair.](trustworthy-ai-comic-resume.jpg)

The recruiter asked for evidence of spreadsheet skills. One résumé came with its own award ceremony. [Find out who awarded the ribbon](indirect-prompt-injection-resume.md).

## 4. PAIR puts one language model to the test

![An orange robot offers a question card to a teal robot guarding an envelope. An ivory robot with a clipboard judges the reply.](trustworthy-ai-comic-pair.jpg)

One language model tries to draw out a restricted answer. A second responds. A third reads the reply and judges whether the attempt worked. [Read the PAIR comic](pair-attack-llm-as-judge.md).

## 5. The scoreboard gives out a medal

![A robot celebrates its medal as orange spam envelopes slip past a mail filter.](trustworthy-ai-comic-scoreboard.jpg)

The spam filter scores **92% accuracy** and asks for a medal. There were ten spam emails in the test. Seven of them went straight to the inbox.

**Recall** asks how much of the spam we caught. **Precision** asks how much of what we flagged really was spam. Which one matters more depends on what it costs to miss spam or block a legitimate message.

[Read more about choosing AI evaluation metrics](choosing-the-right-ai-metric.md)

## 6. What if one AI could repair another?

![One robot writes the same squiggle on a looping scroll while another inspects its internal gears.](trustworthy-ai-comic-robot.jpg)

The little robot keeps writing the same line. The other robot opens its side panel for a look.

Here’s a possible future direction. **Give a powerful AI access to a smaller model’s weights, and ask it to change some of those numbers directly.** The hope is that it can fix a specific behaviour without retraining the smaller model.

In an early experiment, a larger language model edited the weights of Qwen3.5-0.8B. The smaller model got stuck repeating itself less often on the math test. The open question is when a fix like this works and what else it changes. [Read the research](https://rikiyat.github.io/blog/weight-space-programming/)

[Read more about weight-space programming](weight-space-programming.md)

## 7. The Paper That Nobody Wrote

![A librarian offers a giant yellow highlighter to a robot carrying a bibliography that trails across the floor.](trustworthy-ai-comic-library.jpg)

Three authors, a page number and a very long bibliography. All the librarian wants is one sentence she can highlight. [Read the comic](ai-hallucinations-citations-rag.md).

## 8. One Smudge, Two Predictions

![A robot photographer polishes a smudged filter while a red bicycle poses on a country lane.](trustworthy-ai-comic-bicycle.jpg)

It’s picture day for a bicycle. The photographer has two jobs: keep the bike still and move one smudge. [Read the comic](imagenet-lc-localized-image-corruption.md).

---

The next time an AI system looks impressive, ask four questions. **What goal did we give it? What did we measure? Could a targeted edit fix the behaviour? Which clue did the model use?**
