# Choosing the Right AI Metric: Accuracy, Precision, Recall and More

A model gets **92% accuracy**. Sounds impressive. But what if it misses most of the cases you actually care about?

A score is useful only when it answers the right question. Let's make the questions easy to remember.

![A friendly robot sorts emails while a person sees a 92 percent score; some spam gets through and an innocent message is caught.](metrics-spam-illustration.png)

## First, four possible outcomes

Imagine a system that flags something as “positive.” The positive class could mean a spam email, an infected person, or a defective part. The meaning depends on the task.

| | Actually positive | Actually negative |
|---|---|---|
| **Predicted positive** | ✅ True positive: correctly flagged | 🚨 False positive: false alarm |
| **Predicted negative** | ❌ False negative: missed case | ✅ True negative: correctly cleared |

Different metrics look at different parts of this table. That's why no single number tells the whole story.

## Five metrics, five questions

### Accuracy: How often was the model right?

**Correct predictions ÷ all predictions.**

Accuracy counts both correctly flagged and correctly cleared cases. It can be useful when classes are reasonably balanced and mistakes have similar consequences. It can hide problems when positive cases are rare.

### Precision: When the model raised an alarm, how often was it right?

**True positives ÷ all predicted positives.**

High precision means fewer false alarms among the cases flagged. Pay attention to precision when acting on a false alarm is costly.

### Recall: Of all the real positive cases, how many did it find?

**True positives ÷ all actual positives.**

Recall is also called the **true positive rate** or **sensitivity**. Pay attention to it when missing a positive case could be costly.

### False positive rate: How often were actual negatives wrongly flagged?

**False positives ÷ all actual negatives.**

FPR tells us how often the model raises an alarm on cases that were actually negative. Precision and FPR both involve false alarms, but their denominators differ: precision looks at *all flagged cases*; FPR looks at *all actual negatives*.

### F1 score: How well are precision and recall balanced?

F1 is the **harmonic mean** of precision and recall: **2 × precision × recall ÷ (precision + recall)**. It gives a useful single summary when both matter, but it does not tell you the false positive rate or the costs of different errors.

## Example 1: A spam filter with 92% accuracy

Suppose 100 emails arrive: **10 spam and 90 genuine**. The filter catches 3 spam emails, misses 7 and incorrectly flags 1 genuine email as spam. So it correctly clears 89 genuine emails.

| | Actually spam | Actually genuine |
|---|---:|---:|
| **Flagged as spam** | 3 | 1 |
| **Not flagged** | 7 | 89 |

- **Accuracy:** (3 + 89) ÷ 100 = **92%**
- **Precision:** 3 ÷ 4 = **75%**
- **Recall:** 3 ÷ 10 = **30%**
- **False positive rate:** 1 ÷ 90 ≈ **1.1%**
- **F1:** 2 × 3 ÷ (2 × 3 + 1 + 7) ≈ **42.9%**

The accuracy looks good, yet the filter misses **7 of the 10 spam emails**. A trophy for 92% accuracy would be a little premature.

## Example 2: COVID screening

Suppose 10 people have an infection. A screening system flags 2, and both are truly infected; it misses the other 8.

- **Precision:** 2 ÷ 2 = **100%**
- **Recall:** 2 ÷ 10 = **20%**

Every positive result was correct, but most infected people were missed. If the purpose is to find as many infected people as possible, recall deserves close attention. Precision also matters because false positives can have consequences. This is a hypothetical example, not medical advice or a claim about a particular test.

## How do you choose?

Ask what the model is for, what each mistake costs, and how common the positive cases are. Then examine **more than one metric**, using a representative evaluation dataset and a clearly stated decision threshold. Changing the threshold can change both missed cases and false alarms.

**The best score is the one that helps you make the right decision—not merely the largest percentage on the slide.**

Further reading: [Google Machine Learning Crash Course: Classification metrics](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall).
