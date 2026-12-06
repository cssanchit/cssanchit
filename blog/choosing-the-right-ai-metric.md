# Choosing the Right AI Metric: A Detective's Guide to Accuracy, Precision and Recall

Your AI model is **92% accurate**. The team is happy. Someone is ordering cake.

Then you discover it missed most of the cases it was supposed to find. Maybe pause the cake.

A single score cannot tell the whole story. Let's meet the metrics as different questions a detective might ask.

![A robot detective checks all cases, examines flagged cases, chases missed cases and discovers an innocent case caught in a net.](metrics-detective-comic.png)

*Top left: all decisions. Top right: flagged cases. Bottom left: missed cases. Bottom right: a false alarm.*

## First: what are we trying to find?

Call the thing we want to detect the **positive class**. It could be spam, an infection or a defective part. A “positive” is a label—it does not mean good news.

Every decision falls into one of four groups:

| | **Actually positive** | **Actually negative** |
|---|---|---|
| **AI says positive** | ✅ Found it (**true positive**) | 🚨 False alarm (**false positive**) |
| **AI says negative** | 🕵️ Missed it (**false negative**) | ✅ Correctly cleared (**true negative**) |

Keep this map nearby. Each metric simply looks at a different group of cases.

## 1. Accuracy: “How often was I right?”

> **Correct decisions ÷ all decisions**

It counts both correctly found positives and correctly cleared negatives.

Think of an exam score: how many answers were correct overall? Useful—but if one class is rare, a model can score well while barely finding it.

## 2. Precision: “When I raised an alarm, was I right?”

> **True positives ÷ all predicted positives**

Look only at the cases the AI **flagged**. How many really were positive?

**Memory trick:** Precision checks the detective's *accusations*. False accusations lower precision.

## 3. Recall: “How many of the real cases did I find?”

> **True positives ÷ all actual positives**

Look at **all the real positive cases**, including the ones the AI missed. How many did it find?

**Memory trick:** Recall checks the detective's *search*. Escaped cases lower recall. Recall is also called sensitivity or true positive rate.

### Precision vs recall: same detective, different question

| Ask about… | Question | Metric |
|---|---|---|
| **Cases flagged by the AI** | “How many flags were right?” | **Precision** |
| **Cases that really were positive** | “How many did we find?” | **Recall** |

The numerator is the same—correctly found cases—but the group you divide by is different.

## 4. False positive rate: “How often did I trouble an innocent case?”

> **False positives ÷ all actual negatives**

Look at cases that were **actually negative**. What fraction did the AI wrongly flag?

Precision and false positive rate both care about false alarms, but compare different groups. Precision asks how reliable flags are; FPR asks how often negative cases get flagged.

## 5. F1 score: “How are precision and recall doing together?”

F1 combines precision and recall using their **harmonic mean**. It is useful when both finding positives and making reliable flags matter.

A single F1 score does not show the false positive rate or the real-world cost of each error. Keep the individual metrics nearby.

> **F1 = 2 × precision × recall ÷ (precision + recall)**

## Example 1: The 92% accurate spam filter

Now for the cake. We test a filter on **100 emails**: 10 are spam and 90 are genuine. It catches 3 spam emails, misses 7 and wrongly flags 1 genuine email.

| | **Actually spam** | **Actually genuine** |
|---|---:|---:|
| **Flagged as spam** | 3 caught | 1 false alarm |
| **Not flagged** | 7 missed | 89 correctly cleared |

- **Accuracy:** (3 + 89) ÷ 100 = **92%**
- **Precision:** 3 ÷ 4 flagged = **75%**
- **Recall:** 3 ÷ 10 actual spam = **30%**
- **False positive rate:** 1 ÷ 90 genuine = **about 1.1%**
- **F1 score:** **about 42.9%**

The filter is often right overall, but **7 out of 10 spam emails escape**. Whether that is acceptable depends on the job and the cost of mistakes.

## Example 2: COVID screening

Suppose 10 people are infected. A screening system reports 2 positives, both correct; it misses the other 8.

**Precision = 2 / 2 = 100%**: every positive result was right.

**Recall = 2 / 10 = 20%**: most infected people were missed.

If the goal is to catch as many infections as possible, recall deserves close attention. False positives can also have consequences, so precision matters too. This is a hypothetical illustration, not a claim about a particular test or medical advice.

## Which metric should I choose?

Start with the mistake that matters:

- **Missing a positive is costly?** Pay close attention to recall.
- **Acting on a wrong alarm is costly?** Examine precision and false positive rate.
- **Need a summary of precision and recall?** Consider F1, alongside the individual metrics.
- **Classes balanced and errors similarly costly?** Accuracy can be useful too.

Use a representative test set and state the decision threshold: changing the threshold can change missed cases and false alarms. The point is to use **the right combination of metrics for the decision**.

Further reading: [Google Machine Learning Crash Course: Classification metrics](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall).
