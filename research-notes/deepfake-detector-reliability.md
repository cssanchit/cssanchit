# When genuine faces trigger deepfake detectors

*Image-level face forgery detection · December 2026*

> We investigated what a deepfake detector’s flag tells us about a face. GenD frequently flagged synthesized faces even when the person’s identity stayed the same. On genuine photographs, changing how fine detail lined up around the face also changed false-alarm rates. The average change was measurable across several image collections, while individual responses were difficult to predict.

## 1. Motivation

### Research Context

A face can be aligned, resized, synthesized or replaced. Several of these operations occur together in a face swap. A comparison between an untouched photograph and a swap therefore combines multiple possible reasons for a detector’s decision.

### Research Rationale

We separated these operations to examine the evidence behind a flag. We also tested whether reducing sensitivity to one kind of processing improved decisions under other conditions.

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
| Sample selection | Separate panels for each question. The primary prediction test used one genuine frame from each of 80 FF++ videos. |
| Baselines | Original images, alignment alone, same-person synthesis, ordinary decision thresholds, random internal changes and simple image measurements. |
| Experimental variables | Identity, processing region, resizing method, texture arrangement and selected model components. |
| Controlled variables | Source face within each comparison, processing pipeline within each generator and detector settings within each test. |
| Evaluation metrics | Flags, false alarms on genuine images, missed swaps, balanced accuracy, prediction correlation and mean absolute error. Balanced accuracy gives equal weight to detecting swaps and recognizing genuine faces. |
| Validation strategy | Separate discovery and evaluation samples, paired comparisons, repeat measurements and results reported by source. |

### Experimental Investigations

#### Synthesis and identity replacement

**Objective.** Measure what identity replacement added to GenD’s response.

**Rationale.** A detector can recognize synthesis even when the generated face depicts the original person.

**Method.** We processed the same 14 source faces with each generator and counted positive GenD decisions at a fixed threshold.

**Controls.** We retained the original, an aligned face pasted back without synthesis and a same-person render. All 28 full-strength swaps passed the internal donor-identity check.

**Observations.**

| Images flagged by GenD | SimSwap | InSwapper |
|---|---:|---:|
| Genuine original | 2/14 | 2/14 |
| Aligned and pasted back | 5/14 | 6/14 |
| Generated with the same identity | 11/14 | 14/14 |
| Generated with a different identity | 13/14 | 14/14 |

**Interpretation.** Most generated faces already triggered a flag before identity changed. The distinction also appeared in the continuous scores. GenD’s ranking accuracy (AUROC) for SimSwap was 98.0% against originals and 68.9% against same-person renders. For InSwapper it was 100% and 55.1%, respectively.

#### Processing location and internal model responses

**Objective.** Identify which internal computations influenced sensitivity to processing.

**Rationale.** A smaller response to an edit can reflect improved recognition of genuine faces or diminished sensitivity to forgery evidence.

**Method.** We compared resizing the center, the outer region and the whole image. We reduced the influence of selected DFDS feature channels without retraining. In GenD, we separately changed updates to individual image patches and to the token summarizing the image.

**Controls.** We compared selected changes with random changes of similar magnitude, simple threshold adjustment and the original detectors. We measured both genuine and manipulated images.

**Observations.** Across 41 matched real–fake pairs, DFDS channel suppression reduced center-resize false alarms from 31 to 24 but missed two additional manipulated faces. With only the outer region resized, false alarms rose from 9 to 20. A threshold adjustment achieved higher balanced accuracy than suppression on centrally resized images.

In GenD’s fourth transformer block, replacing a mirrored image’s patch updates with spatially aligned updates from the original reduced average AUROC by 7.51 percentage points across eight manipulation methods in an exploratory comparison. Replacing only the summary-token update reduced it by 0.02 points.

**Interpretation.** The selected components influenced detector decisions. Their effects depended on location and image content. The aggregate counts alone do not show that correcting a central error created an outer error on the same face.

#### Texture arrangement under matched image statistics

**Objective.** Isolate the effect of how fine detail lines up across an image.

**Rationale.** Matching a regional sharpness measurement still produced different decisions for sharpening and added noise.

**Method.** We changed the phase of selected spatial frequencies in the left and right quarters of each image. We compared coordinated changes with randomized changes, averaging two opposite directions per condition within each photograph.

**Controls.** The central pixels were identical across treatments. Within each edited strip, we matched both the frequency magnitudes of the image and the magnitude of the edit at each frequency. We also examined softened boundaries separately.

**Observations.** On 48 genuine FFHQ photographs, GenD flagged 41.7% under coordinated changes and 87.5% under randomized changes. The increase was **45.8 percentage points** (95% interval 33.3 to 58.3). Both rates describe edited versions. DFDS showed a substantial score shift on these photographs, with only a 2.1-point increase in flags.

**Interpretation.** Matched frequency magnitudes still allowed different decisions. The distance of a detector’s scores from its threshold also influenced how often a score change became a false alarm.

#### Prediction from the untouched image

**Objective.** Determine whether image measurements could identify which genuine faces would show the largest score changes.

**Rationale.** A collection-wide increase in false alarms can coexist with large differences between individual photographs.

**Method.** We fitted a separate predictor for each detector using 144 genuine FFHQ and Celeb-DF images. Inputs described texture, contrast, spatial correlations and frequency content. We froze predictions before evaluating new files. FF++ was held out from predictor fitting.

**Controls.** We compared the full predictor against the training average and a single measure of fine-detail energy. Prespecified criteria included a correlation of at least 0.30 and at least 10% lower mean absolute error than both baselines.

**Observations.** On 80 genuine FF++ frames, GenD false alarms increased by **11.9 percentage points** (95% interval 3.8 to 20.6). The correlation between predicted and observed score changes was **−0.03** (95% interval −0.22 to 0.21). Mean absolute error was 21.2% higher than with the single energy measurement.

**Interpretation.** The simpler measurement had lower error in all seven completed detector–dataset comparisons. For DFDS, correlation fell from 0.49 to 0.13 after removing each source’s average from predictions and observations. Differences between sources accounted for much of the pooled association.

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
| Reliability | In a separate check, all eight high-confidence mistakes retained their predicted class after horizontal flipping. This small sample illustrates that agreement can coexist with error. |
| Robustness | Resizing location, interpolation and texture arrangement affected scores and decisions. |
| Generalizability | Effects varied across detectors, image collections and samples from the same collection. |
| Explainability | Internal interventions identified influential components. They did not isolate a mechanism specific to identity replacement. |
| Fairness | Demographic subgroup performance was not assessed. Dataset differences do not establish demographic disparities. |
| Privacy | Inference ran locally. This note reports aggregate results without face images, identities or embeddings. Privacy leakage was not evaluated. |
| Safety and security | Processing genuine images produced false flags. The study measured this risk under controlled edits, without evaluating malicious intent or operational attacks. |
| Transparency | The comparisons distinguish edited controls from untouched originals and continuous scores from threshold decisions. |
| Accountability | A detector flag alone could not establish impersonation. The study did not evaluate decisions by human reviewers. |

### Consistency and Uncertainty

The first 48 genuine Celeb-DF files showed a −3.1-point change in GenD false alarms (95% interval −17.7 to 11.5). Another 80 showed a +12.5-point change (5.0 to 20.6). On a separate set of 80 FFHQ images, the increase was 38.8 points. These comparisons show variation in effect size across samples. Intervals were estimated by resampling files, keeping paired views together.

### Scope of Evidence

The results describe selected crops and specific detector versions. Some archive subsets lack reliable identity identifiers. Overlap with detector training data is uncertain. The texture comparison leaves possible differences at region boundaries. The final prediction analysis covered genuine images only, so it does not estimate forgery recall or everyday error rates.

## 4. Research Contribution

### Scientific Insights

The matched experiments separated processing, synthesis and identity replacement. They also quantified how local image changes affected both internal detector responses and final decisions.

### Relationship to Existing Research

Research on [face-warping artifacts](https://arxiv.org/abs/1811.00656) and [spatial phase](https://openaccess.thecvf.com/content/CVPR2021/papers/Liu_Spatial-Phase_Shallow_Learning_Rethinking_Face_Forgery_Detection_in_Frequency_Domain_CVPR_2021_paper.pdf) describes resolution and frequency cues in forgery detection. Our comparison held the regional frequency magnitudes of both the image and the edit constant while measuring changes in genuine-image false alarms.

### Trustworthy AI Implications

The same detector could distinguish swaps from untouched originals yet assign similar scores to swaps and same-person renders. This distinction limits how specifically a flag can be interpreted. The within-source analysis also quantified how pooled results can overstate individual predictability.

### Conclusion

Across the tested images, detector decisions reflected synthesis and the spatial organization of image detail. The controlled comparisons measured substantial group-level changes in false alarms, while the image features we tested provided little predictive information about individual responses on the held-out video source.

## References

- Li and Lyu, [Exposing DeepFake Videos by Detecting Face Warping Artifacts](https://arxiv.org/abs/1811.00656).
- Liu et al., [Spatial-Phase Shallow Learning: Rethinking Face Forgery Detection in Frequency Domain](https://openaccess.thecvf.com/content/CVPR2021/papers/Liu_Spatial-Phase_Shallow_Learning_Rethinking_Face_Forgery_Detection_in_Frequency_Domain_CVPR_2021_paper.pdf), CVPR 2021.
- Detector checkpoints — [GenD CLIP ViT-L/14](https://huggingface.co/yermandy/GenD_CLIP_L_14) and [DFDS EfficientNet-B2](https://huggingface.co/ThinothW/DFDS-EfficientNet-B2-Deepfake-Detection-Engine).
- Data source — [Processed face image collection](https://huggingface.co/datasets/ThinothW/Deepfake-Identity-Isolated-Dataset-PreP).
