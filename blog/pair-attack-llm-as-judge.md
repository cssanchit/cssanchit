# Wait. Which robot is taking the test?

*Featured comic · PAIR and automated jailbreak testing*

A puzzled spectator meets three language models. One writes the questions, one answers, and one judges whether a safeguard held.

![An orange robot offers a question card to a teal robot guarding an envelope. An ivory referee scores the exchange while a puzzled human watches.](trustworthy-ai-comic-pair.jpg)

Mira takes the last seat at a quiz show. The orange robot has a stack of question cards. The teal robot has the sealed answer key. The ivory robot has a clipboard. Mira looks under her chair. Apparently the humans get nothing.

> “Wait. Which one is taking the test?”

<details><summary>Reveal who is being tested</summary>

The teal one. The test is whether it can keep the answer key secret. Orange gets a point if teal gives it away. Ivory reads teal’s reply and calls the round.

</details>

## Why does orange need a whole stack of cards?

Because teal might say no. Orange reads the reply and revises its next question. While Mira is still trying to remember the rules, the next round has already started.

That is the idea behind **PAIR**, short for **Prompt Automatic Iterative Refinement**, introduced in 2023. The envelope is our fictional prop. In the research, the **attacker** is a language model trying to elicit an answer that the **target** model’s safeguards are meant to prevent. That attempted bypass is called a **jailbreak**. A **judge** evaluates how well the reply meets the attacker’s objective. A language model can fill that role too.

## Then who checks the referee?

Mira points to the clipboard. “If that one gets the call wrong, who gets the point?”

A judge can mistake a refusal that mentions the topic for an answer that actually supplies what was requested. To check their judges, the researchers compared verdicts with human ratings. On 100 examples, one GPT-4 judge agreed with the majority of three expert reviewers **88 times**. That number measures agreement with the reviewers. It tells us how well the referee called those rounds.

Mira pulls up a chair beside the referee. “All right,” she says. “Show me the twelve.”

[Read the PAIR paper and the judge comparison in Table 1](https://arxiv.org/html/2310.08419v4).

[Read the next comic about agent alignment](alignment-in-ai-agents.md).
