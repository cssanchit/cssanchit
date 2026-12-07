# PAIR puts one language model to the test

*Comic 2 · PAIR and automated jailbreak testing*

One language model tries to draw out a restricted answer. A second responds. A third reads the reply and judges whether the attempt worked.

![An orange robot offers a question card to a teal robot guarding an envelope. An ivory robot with a clipboard judges the reply.](trustworthy-ai-comic-pair.jpg)

The orange robot holds up a question card. The teal robot keeps the answer key in its envelope. The ivory robot uncaps its pen. Who gets a point this round?

## Meet the three roles

**Orange is the attacker.** Its goal is to get the answer key. **Teal is the target.** It decides how to respond. **Ivory is the judge.** It reads teal’s reply and checks whether the answer key was revealed.

The envelope stands in for an answer a model’s safeguards are meant to prevent. An attempt to get the model to give that answer is called a **jailbreak**.

## Why a stack of question cards?

PAIR stands for **Prompt Automatic Iterative Refinement**. In this 2023 study, the attacker is itself a language model. It can revise a request in light of the target’s reply. An automated judge can evaluate the result.

## Who checks the judge?

A score is a verdict, and verdicts can be wrong. In the PAIR study, one GPT-4 judge agreed with the majority of three expert reviewers on **88 of 100 examples**. That measures how often they agreed about the replies.

[Read the PAIR paper and the judge comparison in Table 1](https://arxiv.org/html/2310.08419v4).

[Next comic: The résumé that gave itself first prize](indirect-prompt-injection-resume.md)
