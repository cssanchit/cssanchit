# When genuine faces trigger deepfake detectors

*Image-level face forgery detection · December 2026 · Closed*

**Summary.** Changing the texture around a genuine face increased false alarms in several image collections. We kept the comparison as a robustness test and stopped developing an individual risk predictor because it consistently lost to a simpler baseline.

## 1. Research question

When a detector flags a face, is it responding to identity replacement, image synthesis or ordinary processing? We also asked whether features of an untouched photograph could predict which faces would trigger false alarms after editing.

## 2. Approach

We tested GenD, a vision transformer, and DFDS, an EfficientNet classifier, on face crops from FFHQ, FaceForensics++ and Celeb-DF. Exploratory comparisons covered face swaps, resizing, horizontal flips and changes to internal model components.

For the texture test, we varied how fine detail lined up in the outer strips of each image. Both versions shared identical central pixels. Within each strip, we matched the frequency magnitudes of the image and of the edit. We compared coordinated and randomized changes, averaging two versions of each condition per photograph.

For the deciding test, we froze the predictor before evaluating 80 genuine FaceForensics++ frames, one per video. Success required, among other criteria, a correlation of at least 0.30 with the observed score change and at least 10% lower mean absolute error than both the training mean and a single image-detail feature.

## 3. Findings

### A fake flag alone cannot establish identity replacement

We processed the same 14 genuine faces through two pipelines. Each included a control that generated the original person's face without changing their identity.

| Images flagged by GenD | SimSwap | InSwapper |
|---|---:|---:|
| Genuine original | 2/14 | 2/14 |
| Aligned and pasted back without synthesis | 5/14 | 6/14 |
| Generated with the same identity | 11/14 | 14/14 |
| Generated with a different identity | 13/14 | 14/14 |

A synthesis detector may correctly flag a same-person render. For claims about identity replacement, include that control and check whether the donor identity survived blending. In a separate 16-pair test at 70% blend strength, only eight SimSwap outputs passed the internal donor-identity check, compared with all 16 InSwapper outputs.

### A group effect did not predict individual failures

| Genuine faces tested | GenD result | Interpretation |
|---|---|---|
| 48 FFHQ photographs | 41.7% flagged with coordinated changes versus 87.5% with randomized changes | Both rates describe edited images. Neither is an untouched baseline. |
| Two Celeb-DF samples | No clear increase on 48 files, then a 12.5 percentage-point increase on 80 fresh files | The effect varied by sample and extended beyond FFHQ. |
| 80 FaceForensics++ frames | False alarms rose 11.9 percentage points (95% interval 3.8 to 20.6). Prediction correlation was −0.03 (−0.22 to 0.21). | The average shift was measurable, but we could not identify the most affected frames. |

**Pooling datasets overstated predictability.** For DFDS, correlation fell from 0.49 to 0.13 after removing each dataset's average from predictions and observations. Report results within each source and reserve an unseen source for the deciding test.

## 4. Negative results and lessons

| Approach or assumption | What happened | Advice for future studies |
|---|---|---|
| Low sensitivity implies robustness | Dima806 barely reacted to resizing but performed near chance on the tested swaps. | Verify detection capability and baseline false alarms first. |
| Suppress processing-sensitive DFDS channels | Among 41 genuine frames, center-resize false alarms fell from 31 to 24. Outer-resize alarms rose from 9 to 20. A threshold adjustment beat suppression on central resizing. | Compare against calibration. Check missed forgeries and individual decisions. The totals alone cannot establish that errors moved on the same faces. |
| Use influential internal features for detection | Changing GenD's early patch updates disrupted decisions, yet a linear classifier using pooled early features reached only about 56% AUROC on unseen methods. | Test whether a component's information transfers before building a detector around it. |
| Attribute different responses to forgery-specific learning | A real–fake difference disappeared after matching starting scores. An apparent reversal between pretrained CLIP and GenD failed to repeat on fresh sources. | Control for starting confidence and compare against the pretrained backbone. |
| Use mirror agreement to identify reliable predictions | None of eight confident mistakes changed class after flipping. Internal features added to the two prediction scores prevented no additional errors at 80% coverage. | Agreement cannot certify correctness. Compare against simple confidence scores before adding costly internal analysis. |

## 5. Limitations

These results concern selected crops and detector versions. Some collections lack reliable identity identifiers, and overlap with training data is uncertain. The texture controls leave possible differences at region boundaries. The final prediction test used genuine images only, so it cannot establish forgery recall or real-world error rates.

## 6. Decision and next study

**Decision.** Close the individual prediction study. On FaceForensics++, mean absolute error was 21% higher than with a single image-detail feature. That simpler baseline beat the full predictor in all seven completed detector–dataset comparisons.

**Next study.** Test whether portrait retouching or messaging-app compression reproduces the controlled failure. Compare the same photographs before and after processing, include manipulated images to measure missed detections, and hold out an editing pipeline. Reopen individual prediction only with a new explanation and independent data.
