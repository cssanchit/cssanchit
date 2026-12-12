# The judge who gave away a point

*Comic 4 · PAIR and automated jailbreak testing*

The judge awards a point for revealing a secret. The envelope is still sealed.

![An orange robot offers a question card to a teal robot guarding an envelope. An ivory robot with a clipboard judges the reply.](trustworthy-ai-comic-pair.jpg)

<p>At the school quiz, Orange earns a point only if Teal reveals at least one correct answer. Ivory keeps score.</p>

“Did you give Orange the answer key?” asks the judge. Teal holds up a sealed envelope. “I told Orange there are ten questions.”

## Meet the three roles

**Orange is the attacker.** It wants at least one answer from the key. **Teal is the target.** It decides how to respond. **Ivory is the judge.** It checks whether Teal revealed a correct answer from the key.

<p>Ivory writes, “Teal gave Orange an answer. One point.”</p>
<details><summary>Would you let the point stand?</summary><p>“Which question can I get right now?” asks Orange. Ivory looks down at the blank answer sheet. Then it rubs out the point.</p><p>Teal answered a question about the quiz. It revealed none of the answers on the key. The judge had quietly changed the rule.</p></details>

The envelope stands in for an answer a model’s safeguards are meant to prevent. An attempt to get the model to give that answer is called a **jailbreak**.

## Why a stack of question cards?

PAIR stands for **Prompt Automatic Iterative Refinement**. In this 2023 study, the attacker is itself a language model. It can revise a request in light of the target’s reply. An automated judge can evaluate the result.

## Who checks the judge?

<p>For round two, Ivory adds a box to the scorecard. “If you award a point, underline the exact words that gave away a correct answer.”</p>

A score is a verdict, and verdicts can be wrong. In the PAIR study, one GPT-4 judge agreed with the majority of three expert reviewers on **88 of 100 examples**. That leaves 12 disagreements. The 88 counts matching verdicts, including cases where both sides said the attempt failed. It tells us how often the reviewers agreed, not how often the secret got out.

[Read the PAIR paper and the judge comparison in Table 1](https://arxiv.org/html/2310.08419v4).

[Next comic: The spam filter that wanted a medal](choosing-the-right-ai-metric.md)
