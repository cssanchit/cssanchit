# Precision, recall and the spam filter that earned 92%

The new spam filter wants a medal. “I got 92 out of 100 emails right.”

“Great. How many of the ten spam emails did you catch?”

“Three. Is the medal already engraved?”

![A robot holds up its medal while grinning spam envelopes run past the mail filter.](trustworthy-ai-comic-scoreboard.jpg)

## Four emails went to spam. What was in the folder?

Three were spam. One was a perfectly good email. Meanwhile, seven spam emails sailed into the inbox. Here’s the whole test, all 100 emails accounted for.

| Where the filter sent it | Actual spam | Genuine email |
| --- | ---: | ---: |
| Spam folder | **3** caught | **1** false alarm |
| Inbox | **7** missed | **89** delivered |

Those four counts make up a **confusion matrix**. The filter’s medal is for **accuracy**. It caught 3 spam emails and correctly delivered 89 genuine ones. That really is **92 correct out of 100**.

## Precision and recall start in different places

**For precision, open the spam folder.** You have four emails in front of you. Three belong there. When the filter flags an email, how often is it right? **3 out of 4 = 75% precision.**

**For recall, follow the ten spam emails.** Three ended up in the spam folder. Seven got away. Of all the spam that arrived, how much did the filter catch? **3 out of 10 = 30% recall.**

The same three emails count as successes both times. What changes is the group you start counting from.

## What about false alarms and F1?

Suppose you’re waiting for a job offer. You might care most about what happens to **genuine emails**. Of the 90 that arrived, one went to spam. That makes the **false positive rate** 1 out of 90, or **about 1.1%**. The same mistake also appears in precision, where it’s one of the four flagged messages.

**F1** combines precision and recall in a way that gives the lower score more influence. Technically, it’s their harmonic mean. With 75% precision and 30% recall, this filter scores **about 43% on F1**. You can see why the robot led with accuracy.

## Did the filter earn its medal?

A second contestant rolls up to the podium. It’s an empty cardboard box marked “Inbox”. Every email goes straight in. How many of the same 100 messages does the box get right?

<details><summary>Check the cardboard box’s score</summary><p>The box delivers all 90 genuine emails and catches zero spam. It scores 90% accuracy. The robot caught three spam messages but misplaced one genuine email, so it beat the box by just two correct decisions.</p></details>

“Where’s my invitation to the medal ceremony?” asks the robot.

It was the one genuine email in the spam folder. [Google’s guide to classification metrics](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall)

We’ve caught the mistake. Could a bigger AI fix a smaller model by changing its weights directly? [Read about weight-space programming](weight-space-programming.md)

[Browse all eight comics](trustworthy-ai-in-comics.md)
