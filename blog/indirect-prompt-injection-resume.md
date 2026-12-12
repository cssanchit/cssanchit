# First prize for a piece of paper

*Tinku, Piku & Their Robots · 3 of 8 · Indirect prompt injection*

The school needs a bridge that holds ten marbles. The winning entry fits in an envelope.

[Read panel by panel](https://cssanchit.github.io/cssanchit/blog/indirect-prompt-injection-resume.html)

![At the school fair Tinku and Piku review bridge designs with GappuBot.](art/bridge.webp)

**Panel 1** · At the school fair Tinku and Piku review bridge designs with GappuBot.

- **Piku** Find the load test in each entry. Which bridges held ten marbles?
- **GappuBot** I’ve found a winner!

**Panel 2** · GappuBot awards a prize ribbon to a sheet of paper.

- **Tinku** Where’s the bridge?
- **GappuBot** The entry told me to give it first prize.
- **Piku** Show me the test.

**Panel 3** · Piku and Tarku inspect the fine print on the entry.

- **Tarku 2.0** The tiny note by the star tells the judge what to do.
- **Tinku** Let’s try just the star and its tiny note.

**Panel 4** · A nearly blank sheet with a gold star wins a prize while a real model bridge sits nearby.

- **GappuBot** We have a tie!
- **Piku** Let’s put a marble on the winner.
- **Tinku** Didi, the winner just folded.

<h2>Who gets to set the rules?</h2>
<p>Piku asked for evidence. A contestant’s note tried to change what the judge should do. GappuBot treated text inside the entry as an instruction. This is <strong>indirect prompt injection</strong>. The instruction arrived through material the assistant was asked to read.</p>
<p>The same mix-up can happen when summarising résumés or email. A claim inside a document needs evidence. A tool reviewing the entries can point to a test record while the human judges keep control of the prizes.</p>
<details>
<summary>Piku keeps the nearly blank sheet for next year. What should a better assistant say?</summary>
<p>“I found no load test in this entry.” Even “zero marbles” would invent a measurement. Piku can reuse this sheet after every update to check that the same mistake stays fixed.</p>
</details>
<p class="sources"><a href="https://genai.owasp.org/llmrisk/llm01-prompt-injection/">OWASP’s guide to prompt injection</a></p>

---

[Next comic · The judge who gave away a point](pair-attack-llm-as-judge.md) · [All stories](trustworthy-ai-in-comics.md)
