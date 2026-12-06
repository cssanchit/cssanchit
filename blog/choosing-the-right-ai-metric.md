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

**For precision, open the spam folder.** You have four emails in front of you. Three belong there. When the filter flags an email, how often is it right? **3 out of 4 = 75% precision.** A careful detective asks a similar question about the people they accuse.

**For recall, follow the ten spam emails.** Three ended up in the spam folder. Seven got away. Of all the spam that arrived, how much did the filter catch? **3 out of 10 = 30% recall.** Picture a net in a pond. To judge the catch, you have to count the fish that escaped, too.

The same three emails count as successes both times. What changes is the group you start counting from.

## What about false alarms and F1?

Suppose you’re waiting for a job offer. You might care most about what happens to **genuine emails**. Of the 90 that arrived, one went to spam. That makes the **false positive rate** 1 out of 90, or **about 1.1%**. The same mistake also appears in precision, where it’s one of the four flagged messages.

**F1** combines precision and recall in a way that gives the lower score more influence. Technically, it’s their harmonic mean. With 75% precision and 30% recall, this filter scores **about 43% on F1**. You can see why the robot led with accuracy.

## Which metric would you ask for?

Imagine a screening exercise with ten infected people. The system flags two people, both of whom are infected. **Precision is 100%. Recall is 20%.** If the goal is to find infections, eight people who needed follow-up slipped through.

Back at the inbox, ask what costs more in your situation. Fishing a job offer out of the spam folder? Start with precision and the false positive rate. Clearing scams out of the inbox? Start with recall. Then check both kinds of error at the setting you plan to use. [Google’s guide to classification metrics](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall)

We’ve caught the mistake. Could a bigger AI fix a smaller model by changing its weights directly? [Read about weight-space programming](weight-space-programming.md)

[Back to The Genie, the Scoreboard, and the Robot](trustworthy-ai-in-comics.md)
