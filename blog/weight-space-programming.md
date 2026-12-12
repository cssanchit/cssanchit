# Let me double-check

*Tinku, Piku & Their Robots · 6 of 8 · Weight-space programming*

A maths question, three metres of paper and a repair that seems a little too good.

[Read panel by panel](https://cssanchit.github.io/cssanchit/blog/weight-space-programming.html)

![Tinku is buried under a long roll of paper from GappuBot.](art/repair.webp)

**Panel 1** · Tinku is buried under a long roll of paper from GappuBot.

- **Tinku** Have you finished my maths puzzle?
- **GappuBot** Let me double-check.
- **Tinku** You said that three metres ago.

**Panel 2** · Piku and Tarku inspect the little orange robot’s open hatch.

- **Tarku 2.0** I can fix that loop. Pass the screwdriver.
- **Piku** Wait. Two plus two? He says four. Write that down first.

**Panel 3** · GappuBot proudly offers two tiny slips of paper.

- **GappuBot** Two sums. Two answers. Two tiny slips!
- **Tinku** He got the hard one right!

**Panel 4** · Piku checks GappuBot’s results against the marbles on the bench.

- **Piku** Two plus two is FIVE now?
- **Tarku 2.0** Let me double-check.
- **Tinku** Please don’t start.

<h2>Can one model repair another?</h2>
<p>Real AI models don’t have a little gear marked “double-check”. A neural network learns numbers called <strong>weights</strong> that shape its responses. In a weight-space programming experiment, a larger model used tools to inspect and directly edit the weights of a smaller one.</p>
<p>In the researchers’ experiment, Qwen3.5-0.8B often repeated steps until it ran out of space. GPT-6 Astra edited about 0.016% of its weights without retraining it. Here is what the researchers measured on MATH-500.</p>
<table>
<thead>
<tr>
<th>On the MATH-500 test</th>
<th style="text-align: right;">Before the edit</th>
<th style="text-align: right;">After the edit</th>
</tr>
</thead>
<tbody>
<tr>
<td>Responses that hit the length limit</td>
<td style="text-align: right;">93%</td>
<td style="text-align: right;">33%</td>
</tr>
<tr>
<td>Answers scored correct</td>
<td style="text-align: right;">7.9%</td>
<td style="text-align: right;">48.1%</td>
</tr>
</tbody>
</table>
<p>Gemma 3 270M usually finished but made mathematical mistakes. Its score barely changed. GappuBot’s marble mistake is fictional, but you can test for it. Keep a list of problems a model used to solve. After a change, try those again alongside the ones you hoped to fix.</p>
<details>
<summary>If a model gets 60 questions right before a repair and 70 afterwards, how many answers did it fix?</summary>
<p>At least ten, if it saw the same questions. It might have fixed twenty and broken ten. Compare each question before and after, and count both kinds of change.</p>
</details>
<p class="sources"><a href="https://rikiyat.github.io/blog/weight-space-programming/">Weight-space programming experiments and results</a></p>

---

[Next comic · The paper that nobody wrote](ai-hallucinations-citations-rag.md) · [All stories](trustworthy-ai-in-comics.md)
