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

## Could a larger AI repair smaller ones?

That’s a possible future direction. An engineer could show a larger model a recurring failure, ask it to edit the smaller model’s weights, and test the result. The most revealing test might be a problem the little model **already gets right**. Does it still get it right after the repair?

If you’re deciding what “better” means, there’s a robot with a suspiciously shiny accuracy medal in [Choosing the right AI metric](choosing-the-right-ai-metric.md). Next, watch a [cow change species when the scenery changes](shortcut-learning-spurious-correlation.md).
