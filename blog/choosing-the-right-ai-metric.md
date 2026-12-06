# AI Metrics Made Simple: Accuracy, Precision, Recall, F1 and False Alarms

*Trustworthy AI in Comics · Episode 2*

![A robot celebrates an accuracy score, then notices spam envelopes slipping past the filter.](metrics-comic.jpg)

> “Before we hang that medal, has anyone checked what got through?”

**“My model is 92% accurate!”**

Sounds good. But what if it misses most of the cases it was built to find?

A model can look good on one score and still make costly mistakes. Each metric answers a different question. Let's meet them through a teacher, a detective and a fisherman.

## 1. Accuracy: The exam score

A student answers **8 out of 10 questions correctly**. The score is **80%**.

Accuracy asks the same question of an AI model:

> **Accuracy = all correct predictions ÷ all predictions**

It includes both positive and negative cases. It is useful for an overall view, especially when classes are reasonably balanced and mistakes have similar costs.

**The catch:** If only 1 in 100 items is defective, a model that says “nothing is defective” scores 99% accuracy—and finds none of the defects.

## 2. Precision: The detective's accusations

A detective points at **4 suspects**. Later, **3 are confirmed guilty** and 1 is innocent. The precision is **3 out of 4 = 75%**.

> **Precision = correct positive predictions ÷ all positive predictions**

Precision asks: **“When the model raises an alarm, how often is it right?”** It matters when a wrong accusation or false alarm is costly.

Imagine the detective says: “I would rather be careful than accuse an innocent person.” The detective may raise an accusation only when the evidence is strong. That can reduce false accusations, but it may also mean some guilty suspects are not identified. **Precision focuses on avoiding wrong accusations; recall tells us how many guilty suspects were found.**

## 3. Recall: The fisherman's catch

Suppose there are **10 target fish** in a pond. The fisherman catches **8**; the other **2** swim away.

```mermaid
flowchart LR
    A[10 target fish in the pond] --> B[8 caught]
    A --> C[2 missed]
    B --> D[Recall = 8 out of 10 = 80%]
```

> **Recall = correctly found positives ÷ all actual positives**

Recall asks: **“Of all the real positive cases, how many did we find?”** Count both the fish caught and the fish that escaped in the total. Recall matters when missing a case is costly. It is also called **sensitivity** or **true positive rate**.

### Precision versus recall: Which group are we counting?

| | Precision | Recall |
|---|---|---|
| Start with | All cases **flagged** | All cases that **really were positive** |
| Ask | How many flags were right? | How many real cases did we find? |
| Detective's concern | Innocent suspects | Guilty suspects who escaped |

For both, the numerator is correctly identified positive cases. The denominator changes.

## 4. False positive rate: The wrong fish

Suppose **20 non-target fish** are in the pond, and the net accidentally catches **2**. The false positive rate is **2 out of 20 = 10%**.

> **False positive rate = false alarms ÷ all actual negatives**

It asks: **“Of the cases that were actually negative, how many did we wrongly flag?”**

Precision also involves false alarms, but uses a different denominator: it looks at **all flagged cases**, not all actual negatives.

## 5. F1 score: A team report card

Imagine a detective with excellent precision who catches almost nobody. Or one with excellent recall who accuses half the town. Neither number tells the whole story.

**F1 combines precision and recall** into one number, using their harmonic mean:

> **F1 = 2 × precision × recall ÷ (precision + recall)**

It is useful when both matter. Keep the individual scores too: F1 does not show false positive rate or the real-world cost of each mistake.

## Putting it together: The four outcomes

A **positive** is whatever the model is trying to detect. Each decision falls into one of four groups:

| | Actually positive | Actually negative |
|---|---|---|
| **AI says positive** | ✅ Found it: true positive | 🚨 False alarm: false positive |
| **AI says negative** | 🕵️ Missed it: false negative | ✅ Correctly cleared: true negative |

## Example: A spam filter with 92% accuracy

Test 100 emails: **10 spam and 90 genuine**. The filter catches 3 spam, misses 7 and wrongly flags 1 genuine email.

| | Actually spam | Actually genuine |
|---|---:|---:|
| **Flagged as spam** | 3 caught | 1 false alarm |
| **Not flagged** | 7 missed | 89 correctly cleared |

- **Accuracy:** (3 + 89) ÷ 100 = **92%**
- **Precision:** 3 ÷ 4 flagged = **75%**
- **Recall:** 3 ÷ 10 actual spam = **30%**
- **False positive rate:** 1 ÷ 90 genuine = **about 1.1%**
- **F1:** **about 42.9%**

The 92% score looks good, but **7 out of 10 spam emails get through**. Whether that is acceptable depends on the task and the cost of mistakes.

## Example: COVID screening

Suppose 10 people are infected. A screening system reports 2 positives, both correct, and misses the other 8.

- **Precision = 2 / 2 = 100%:** Every positive result was right.
- **Recall = 2 / 10 = 20%:** Most infected people were missed.

If finding infections is the main goal, recall deserves attention. False positives can also have consequences, so precision matters too. This is a hypothetical example, not a claim about a particular test or medical advice.

## Which metric should you choose?

**Costly to miss a case?** Examine recall. **Costly to act on a false alarm?** Examine precision and false positive rate. **Need a precision–recall summary?** Consider F1. **Want the overall picture?** Include accuracy when appropriate.

Use a representative test set, state the decision threshold and look at the metrics together. Changing the threshold can change both missed cases and false alarms.

A useful model is not the one with the biggest number. It is the one that makes the right trade-offs for the job.

Further reading: [Google Machine Learning Crash Course: Classification metrics](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall).

---

**Also in Trustworthy AI in Comics**

- [Alignment Issues in AI Agents](alignment-in-ai-agents.md)
- [Weight-Space Programming](weight-space-programming.md)
