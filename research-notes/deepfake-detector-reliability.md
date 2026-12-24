# When genuine faces trigger deepfake detectors

*Image-level face forgery detection · December 2026*

**Keywords** · deepfake detection, false alarms, face forgery, GenD, DFDS, SimSwap, InSwapper, FaceForensics++, Celeb-DF, FFHQ, texture sensitivity

> We investigated what a deepfake detector’s flag tells us about a face. GenD flagged most same-person renders as synthetic, limiting what a flag alone could establish about identity replacement. On genuine photographs, changing how fine detail lined up around the face also changed false-alarm rates. The change varied across collections, and our image-based predictor showed little association with individual responses on a held-out video source.

[What we tried, why we stopped and what to test next](#practical-lessons-for-researchers)

## 1. Motivation

### Research Context

A face can be aligned, resized, synthesized or replaced. Several of these operations occur together in a face swap. A comparison between an untouched photograph and a swap therefore combines multiple possible reasons for a detector’s decision.

### Research Rationale

We compared stages of the processing pipeline to examine the evidence behind a flag. We also tested whether reducing sensitivity to one kind of processing improved decisions under other conditions.

### Research Questions

- How much of GenD’s response was associated with synthesis before identity changed?
- Which internal components carried processing effects, and how did changing them affect genuine and manipulated faces?
- Did the spatial arrangement of fine detail matter when the amount of detail was held constant?
- Could measurements of an untouched image predict its detector response?

### Hypothesis

If identity replacement were the main cue, swaps would receive substantially higher scores than same-person renders. If the amount of fine detail explained the response, matching that quantity across edits would produce similar scores. Competing explanations included sensitivity to the arrangement of texture, the location of processing and differences between image sources.

## 2. Research Approach

### Experimental Design

We compared multiple versions of each face, changing one aspect of processing where possible. Exploratory tests examined internal model responses. We then fixed a prediction model and its evaluation criteria before scoring new images.

### Experimental Scope

| Component | Description |
|---|---|
| Models or systems | GenD, a vision transformer, and DFDS, an EfficientNet classifier. SimSwap and InSwapper generated the identity controls. |
| Data sources | Cropped faces from a third-party archive containing FaceForensics++ (FF++), Celeb-DF and FFHQ material. OpenFake provided an additional DFDS comparison. |
| Sample selection | Some exploratory analyses reused panels. The final prediction test used previously unused files. The primary prediction test used one genuine frame from each of 80 FF++ videos. |
| Baselines | Original images, alignment alone, same-person synthesis, ordinary decision thresholds, random internal changes and simple image measurements. |
| Experimental variables | Identity, processing region, resizing method, texture arrangement and selected model components. |
| Controlled variables | Source face within each comparison, processing pipeline within each generator and detector settings within each test. |
| Evaluation metrics | A positive fake logit counted as a flag at the default threshold. A flag on a genuine image counted as a false alarm. Balanced accuracy weights genuine and swap detection equally. AUROC measures ranking across thresholds. |
| Validation strategy | We distinguished exploratory comparisons from tests with prespecified criteria. We kept paired views together and reported results by source. |

### Experimental Investigations

#### Synthesis and identity replacement

**Objective.** Measure what identity replacement added to GenD’s response.

**Rationale.** A detector can recognize synthesis even when the generated face depicts the original person.

**Method.** We adapted [Hsu’s same-source comparison](https://arxiv.org/abs/2612.30036) to 14 source crops and 14 donors from distinct recorded videos. Both generators used the same pairs. We counted GenD flags at the default threshold.

**Controls.** We retained the original, an aligned face pasted back without synthesis and a same-person render. For all 28 full-strength swaps, the face-recognition model rated the output closer to the donor than to the source. This model also supplied identity information during generation. The check was internal, and the two pipelines used different native resolutions and alignments.

**Observations.**

| Images flagged by GenD | SimSwap | InSwapper |
|---|---:|---:|
| Genuine original | 2/14 | 2/14 |
| Aligned and pasted back | 5/14 | 6/14 |
| Generated with the same identity | 11/14 | 14/14 |
| Generated with a different identity | 13/14 | 14/14 |

**Interpretation.** GenD distinguished swaps from originals more readily than swaps from same-person renders. With SimSwap, AUROC was 98.0% against originals and 68.9% against same-person renders (95% interval for the latter 52.6%–85.2%). With InSwapper, the corresponding values were 100% and 55.1% (33.7%–73.5%). The intervals reflect the small sample. A same-person render is synthetic, so a synthesis detector can correctly flag it while providing little evidence about identity replacement.

#### Processing location and internal model responses

**Objective.** Identify which internal computations influenced sensitivity to processing.

**Rationale.** A smaller response to an edit can reflect improved recognition of genuine faces or diminished sensitivity to forgery evidence.

**Method.** We downsampled 260-pixel crops to 128 pixels, restored their size and varied where the resized pixels appeared. For DFDS, we fixed 1,145 selected channel weights to their average values on clean discovery images, without retraining the network. A separate GenD experiment compared internal updates from original and mirrored views.

**Controls.** We compared the DFDS intervention with random channel selections, the original detector and a threshold chosen on validation data. The primary 22-pair test required at least a five-point gain in balanced accuracy after central resizing and at most two points of loss in clean balanced accuracy and AUROC.

**Observations.** On the primary test, central-resize balanced accuracy rose by 4.55 percentage points (95% interval 0 to 11.36), while clean balanced accuracy fell by 4.55 points (−11.36 to 0). Both changes fell outside the target range.

An exploratory analysis combined those 22 pairs with 19 additional pairs. For central resizing, balanced accuracy was 62.2% with the original detector, 68.3% with channel suppression and 75.6% with threshold adjustment. Suppression reduced false alarms from 31 to 24 but missed two additional swaps. With only the outer region resized, false alarms rose from 9 to 20.

In GenD’s fourth transformer block, replacing the mirrored image’s patch updates with aligned updates from the original reduced average AUROC by 7.51 percentage points across eight manipulation methods. Replacing only the summary-token update reduced it by 0.02 points. We had selected the block using the same data, so this comparison was exploratory.

**Interpretation.** The interventions revealed sensitivity to processing location and token type. The aggregate counts do not establish that correcting a central error created an outer error on the same face. The mirror experiment measured the influence of patch updates on decisions, without isolating a forgery-specific mechanism.

#### Texture arrangement under matched image statistics

**Objective.** Compare two arrangements of fine detail while matching selected regional statistics.

**Rationale.** Matching a regional sharpness measurement still produced different decisions for sharpening and added noise.

**Method.** We changed the phase of selected spatial frequencies in the left and right quarters of each image. We compared coordinated changes with randomized changes, averaging two opposite directions per condition within each photograph.

**Controls.** We applied the same contrast scaling to all versions of each file to avoid clipping. The central pixels matched across treatments. Within each outer strip, we matched the frequency magnitudes of the image and of the edit relative to the scaled reference. This leaves possible differences at strip boundaries. Softening the boundaries preserved the direction of the FFHQ effect but weakened the spectral match.

**Observations.** On 48 genuine FFHQ photographs, GenD flagged 41.7% under coordinated changes and 87.5% under randomized changes. The increase was **45.8 percentage points** (95% interval 33.3 to 58.3). Both rates describe edited versions. On the same photographs, DFDS’s average fake score rose by 3.53 logit units, while flags increased by 2.1 points. On 48 manipulated Celeb-DF files, GenD detected 46 of 48 under each of the four variants.

**Interpretation.** Regional frequency magnitudes alone did not determine decisions. The initial FFHQ result met the within-source criterion. The first Celeb-DF comparison did not show the prespecified agreement in direction. A later sample showed an increase, as reported below.

#### Prediction from the untouched image

**Objective.** Determine whether image measurements could identify which genuine faces would show the largest score changes.

**Rationale.** A collection-wide increase in false alarms can coexist with large differences between individual photographs.

**Method.** For each detector, we fitted a regularized linear model using the 72 genuine FFHQ and 72 genuine Celeb-DF images from the earlier texture experiments. The target was the mean fake-logit difference between randomized and coordinated edits for each file. Inputs described texture, contrast, spatial correlations and frequency content. We saved predictions before scoring the new files with the detectors. FF++ was held out from predictor fitting.

**Controls.** We compared the predictor with the training average and a regression using only fine-detail energy. The primary GenD test required at least a ten-point increase in false alarms and a positive score shift on FF++, both with positive lower confidence bounds. Prediction criteria included a correlation of at least 0.30 on FF++ and one training-source collection using fresh images, with positive lower bounds, and at least 10% lower mean absolute error than both baselines on FF++.

**Observations.** On 80 genuine FF++ frames, GenD false alarms increased by **11.9 percentage points** (95% interval 3.8 to 20.6). The correlation between predicted and observed score changes was **−0.03** (95% interval −0.22 to 0.21). Mean absolute error was 1.094 logit units with the full model, 0.918 with the training average and 0.903 with energy alone. The full model’s error exceeded the energy baseline by 21.2%.

**Interpretation.** The energy baseline had lower error in all seven completed comparisons. Each detector was evaluated on 80 new files per source from FF++, FFHQ and Celeb-DF. Only DFDS had a complete OpenFake panel. We excluded the incomplete GenD panel. For DFDS, correlation fell from 0.49 to 0.13 after removing each source’s average from predictions and observations. Differences between sources accounted for much of the pooled association.

## 3. Findings

### Principal Results

| Investigation | Comparison | Key observation | Scientific interpretation |
|---|---|---|---|
| Identity | Same-person render vs swap | GenD flagged 11 vs 13 SimSwap images and 14 vs 14 InSwapper images | A synthesis flag provided limited evidence about whose identity appeared. |
| Internal responses | Center vs outer resizing | Suppression reduced false alarms in one region and increased them in the other. | The apparent benefit depended on the processing location. |
| Texture | Coordinated vs randomized phase | GenD false alarms rose by 45.8 points on the 48-image FFHQ panel. | Detail arrangement mattered even with matched regional frequency magnitudes. |
| Prediction | Individual vs group response | Near-zero prediction correlation on FF++ accompanied an 11.9-point rise in false alarms. | The average shift provided little information about which frames were affected. |

### Trustworthy AI Assessment

| Dimension | Assessment |
|---|---|
| Reliability | In a separate GenD check, all eight mistakes with model confidence of at least 90% retained their predicted class after horizontal flipping. This small sample illustrates that agreement can coexist with error. |
| Robustness | Resizing location, interpolation and texture arrangement affected scores and decisions. |
| Generalizability | Effects varied across detectors, image collections and samples from the same collection. |
| Explainability | Internal interventions identified influential components. They did not isolate a mechanism specific to identity replacement. |
| Fairness | Demographic subgroup performance was not assessed. Dataset differences do not establish demographic disparities. |
| Privacy | Inference ran locally. This note reports aggregate results without face images, identities or embeddings. Privacy leakage was not evaluated. |
| Safety and security | Processing genuine images produced false flags. The study measured this risk under controlled edits, without evaluating malicious intent or operational attacks. |
| Transparency | The comparisons distinguish edited controls from untouched originals and continuous scores from threshold decisions. |
| Accountability | A detector flag alone could not establish impersonation. The study did not evaluate decisions by human reviewers. |

### Consistency and Uncertainty

The 48 genuine Celeb-DF files in the texture confirmation panel showed a −3.1-point change in GenD false alarms (95% interval −17.7 to 11.5). Another 80 showed a +12.5-point change (5.0 to 20.6). On a separate set of 80 FFHQ images, the increase was 38.8 points. These comparisons show variation in effect size across samples. The reported 95% intervals are descriptive bootstrap intervals from 10,000 resamples of source pairs or files, keeping related views together. Exploratory comparisons were not adjusted for multiple testing.

### Scope of Evidence

The results describe selected crops and specific detector versions. Some archive subsets lack reliable identity identifiers. DFDS and this evaluation share a dataset collection. Exact training overlap is uncertain, and distinct file or video identifiers do not guarantee distinct people. The texture comparison leaves possible differences at region boundaries. The final prediction analysis covered genuine images only, so it does not estimate forgery recall or everyday error rates.

## 4. Research Contribution

### Scientific Insights

The matched comparisons quantified how GenD’s responses differed among processing alone, same-person synthesis and identity replacement. They also quantified how local image changes affected both internal detector responses and final decisions.

### Relationship to Existing Research

Research on [face-warping artifacts](https://arxiv.org/abs/1811.00656) and [spatial phase](https://openaccess.thecvf.com/content/CVPR2021/papers/Liu_Spatial-Phase_Shallow_Learning_Rethinking_Face_Forgery_Detection_in_Frequency_Domain_CVPR_2021_paper.pdf) describes resolution and frequency cues in forgery detection. Hsu’s [same-source study](https://arxiv.org/abs/2612.30036) directly informed the four identity conditions. Our texture comparison measured genuine-image false alarms while matching the regional frequency magnitudes of both the image and its edit.

### Trustworthy AI Implications

GenD ranked swaps above untouched originals more consistently than it ranked swaps above same-person renders. This distinction limits how specifically a flag can be interpreted. The within-source analysis also quantified how pooled results can overstate individual predictability.

### Practical lessons for researchers

**Decide what a detector flag is supposed to establish before choosing the comparison images.** A same-person render is a positive example for detecting synthesis and a negative example for detecting identity replacement. Keeping those two questions separate changes how the same result should be read.

#### What we tried and why we stopped

| Approach | What limited it | A check worth doing first |
|---|---|---|
| Inferring identity replacement from a high swap-detection score | GenD separated InSwapper swaps from genuine originals with 100% AUROC. Against same-person renders, AUROC fell to 55.1% on the same 14 pairs. The original comparison combined synthesis with identity change. | For each source, retain the original, alignment alone, a same-person render and a swap. Report the two ranking comparisons separately. |
| Suppressing DFDS channels sensitive to resizing | On the 22-pair test, central-resize balanced accuracy rose 4.55 points and clean balanced accuracy fell 4.55 points. Both missed the prespecified targets. In the exploratory 41-pair analysis, suppression reduced central false alarms but increased outer-region false alarms. | Compare against threshold adjustment on validation data. Count false alarms and missed swaps separately for each region before expanding the intervention. |
| Using the amount of fine detail to explain false alarms | Even after matching regional frequency magnitudes, GenD’s flag rate differed by 45.8 percentage points between two arrangements of detail on 48 FFHQ photographs. The first Celeb-DF sample showed a small change in the opposite direction. | Keep each photograph paired across edits. Check for differences at region boundaries and report effects by source before pooling. |
| Predicting individual responses from the original image | On 80 held-out FF++ videos, the full predictor had 21.2% higher mean absolute error than the simple energy baseline. For DFDS, the pooled correlation fell from 0.49 to 0.13 after removing source averages. | Check whether the model predicts variation among images from the same source. Compare it with a constant prediction and one simple image measurement. |

#### Directions still worth exploring

We would prioritize three questions. Each has a small initial test that could change whether a larger study is worthwhile.

1. **Can a detector recognize identity replacement when synthesis is held constant?** Repeat the same-person and different-person comparison on new identities and a generator held out from development. Use an independent identity verifier to check the swaps. Look for a repeatable score difference within source pairs before treating a flag as evidence of replacement.
2. **Can calibration reduce false alarms without missing more swaps?** Choose a threshold on validation data, freeze it, then test genuine and manipulated faces under both central and outer resizing. Track which individual errors appear or disappear. Only pursue a more complex model change if it improves on that threshold while preserving clean performance and swap detection.
3. **Does sensitivity to texture arrangement survive changes in the processing pipeline?** Vary the boundary treatment and compression separately on paired images from multiple collections. Measure how well the frequency magnitudes still match. If the effect depends on one boundary treatment or collection, narrow the claim to that setting.

**A low-cost stopping rule.** Hold out entire videos, keep edited versions together and check results within each collection. If a predictor cannot beat the simple baseline on a new source, investigate what the source differences explain before adding more features.

### Conclusion

Across the tested images, detector decisions reflected synthesis and the spatial organization of image detail. The controlled comparisons measured substantial group-level changes in false alarms, while the image features we tested provided little predictive information about individual responses on the held-out video source.

## References

- Li and Lyu, [Exposing DeepFake Videos by Detecting Face Warping Artifacts](https://arxiv.org/abs/1811.00656).
- Liu et al., [Spatial-Phase Shallow Learning: Rethinking Face Forgery Detection in Frequency Domain](https://openaccess.thecvf.com/content/CVPR2021/papers/Liu_Spatial-Phase_Shallow_Learning_Rethinking_Face_Forgery_Detection_in_Frequency_Domain_CVPR_2021_paper.pdf), CVPR 2021.
- Chih-Chung Hsu, [What a Deepfake Score Does Not Tell You: Same-Source Controls for Face-Forgery and Generated-Video Detectors](https://arxiv.org/abs/2612.30036), preprint, 2026.
- Detector checkpoints — [GenD CLIP ViT-L/14](https://huggingface.co/yermandy/GenD_CLIP_L_14) and [DFDS EfficientNet-B2](https://huggingface.co/ThinothW/DFDS-EfficientNet-B2-Deepfake-Detection-Engine).
- Data source — [Processed face image collection](https://huggingface.co/datasets/ThinothW/Deepfake-Identity-Isolated-Dataset-PreP).
