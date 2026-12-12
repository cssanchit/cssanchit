# Weight-space programming and the robot that kept repeating itself

![A teal robot fills a long roll of paper with the same squiggle while a second robot peers inside its side panel.](trustworthy-ai-comic-robot.jpg)

> “Are you nearly done?”  
> “Let me double-check.”  
> Three metres of paper later… “Let me double-check.”

Imagine you could hand that roll to a much more capable AI and say, **“Can you fix the little one?”**

A neural network has **weights**, the numbers it learns during training. Together they shape how it responds. In **weight-space programming**, the larger model can use tools to inspect the smaller model, choose which numbers to change and write the edits directly. The smaller model then gets another turn on its own.

## A real robot would have run out of paper

In a November 2026 experiment at MIT CSAIL, the little model was Qwen3.5-0.8B. It often repeated steps on maths problems until it ran out of room to give an answer. Researchers gave GPT-6 Astra access to its weights and some practice problems. Astra edited about **0.016% of Qwen’s weights** without retraining it. [Read the experiment](https://rikiyat.github.io/blog/weight-space-programming/)

How would you score the repair? A model that blurts out “seven” every time also finishes quickly. The researchers checked how often Qwen ran out of room and how often it got the answer right.

| On the MATH-500 test | Before the edit | After the edit |
| --- | ---: | ---: |
| Responses that hit the length limit | 93% | 33% |
| Answers scored correct | 7.9% | 48.1% |

The same team tried editing another small model, Gemma 3 270M. It usually finished its answers but made arithmetic and algebra mistakes. Its maths score barely moved. [See both results](https://rikiyat.github.io/blog/weight-space-programming/)

## What would you test before signing the repair slip?

<p>Keep a few problems the model used to solve correctly. Mix them with new examples of the problem you wanted to fix. Score both groups separately so a gain on one cannot hide a loss on the other.</p>

<p>Back in the imaginary repair shop, the mechanic gives the robot two sums. It used to get the first one right. On the second, it used to run out of paper.</p>

“I finished both!” says the robot. “You did,” says the mechanic. “And you got the hard one right. But since when is two plus two five?” She reaches for the repair slip. “Let me double-check.”

[Next comic: The paper that nobody wrote](ai-hallucinations-citations-rag.md)
