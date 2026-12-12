# The spam filter that wanted a medal

*Tinku, Piku & Their Robots · 5 of 8 · Precision and recall*

GappuBot has a score of 92 out of 100. Piku has a cardboard box.

[Read panel by panel](https://cssanchit.github.io/cssanchit/blog/choosing-the-right-ai-metric.html)

![GappuBot wears a gold medal while Tinku cheers.](art/inbox.webp)

**Panel 1** · GappuBot wears a gold medal while Tinku cheers.

- **GappuBot** Ninety-two emails sorted correctly! I accept this medal.
- **Tinku** Who gave it to you?
- **GappuBot** I did. Saves time.

**Panel 2** · Piku introduces a plain cardboard box to a suspicious GappuBot.

- **Piku** Meet your competition. It scored ninety.
- **Tinku** You trained a box?

**Panel 3** · Piku drops all the envelopes into the box as Tarku keeps score.

- **Piku** It puts everything in the inbox. Ninety real emails get through.
- **Tarku 2.0** So do all ten spam emails.
- **GappuBot** I caught three!

**Panel 4** · GappuBot fishes a fancy invitation out of the junk mail.

- **Tinku** Didi, why didn’t we get invited to the medal ceremony?
- **GappuBot** Found it! In my spam folder.
- **Piku** Ah. Your fourth catch.

<h2>How did the box get so close?</h2>
<p>The box got a head start because 90 of the 100 emails were genuine. GappuBot caught three spam messages but lost one genuine invitation. That puts him just two correct decisions ahead.</p>
<table>
<thead>
<tr>
<th>Where the filter sent it</th>
<th style="text-align: right;">Actual spam</th>
<th style="text-align: right;">Genuine email</th>
</tr>
</thead>
<tbody>
<tr>
<td>Spam folder</td>
<td style="text-align: right;"><strong>3</strong> caught</td>
<td style="text-align: right;"><strong>1</strong> false alarm</td>
</tr>
<tr>
<td>Inbox</td>
<td style="text-align: right;"><strong>7</strong> missed</td>
<td style="text-align: right;"><strong>89</strong> delivered</td>
</tr>
</tbody>
</table>
<p>This table is a <strong>confusion matrix</strong>. Accuracy counts the 3 caught and 89 delivered. For the next two measures, follow those same three catches into two different groups.</p>
<p><strong>Spam folder</strong> · 3 spam messages and 1 genuine invitation.<br><strong>All spam</strong> · 3 caught and 7 missed.</p>
<p><strong>Precision</strong> asks how many messages in the spam folder belonged there (3/4, or 75%). <strong>Recall</strong> asks how many of all the spam messages he caught (3/10, or 30%). Their harmonic mean, <strong>F1</strong>, is about 43%. The false positive rate is 1 of 90 genuine messages, about 1.1%.</p>
<details>
<summary>If GappuBot rescues just the invitation, which score stays at 30%?</summary>
<p>Recall. He still catches three of ten spam emails. Precision rises to 100% because all three messages left in the spam folder belong there. Seven spam emails still get through.</p>
</details>
<p class="sources"><a href="https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall">Google’s guide to classification metrics</a></p>

---

[Next comic · Let me double-check](weight-space-programming.md) · [All stories](trustworthy-ai-in-comics.md)
