# Can a second model repair adversarial errors in ViT-B?

*Adversarial robustness in ImageNet classification · December 2026*

**Keywords** · ViT-B, Swin-L, vision transformers, ImageNet-1K, RobustBench, L∞ (Linf) 4/255, adversarial robustness, gradient margins, patch reconstruction, model ensembles

> We studied why small changes to image pixels can overturn a vision transformer’s decision. On 48 selected images, replacing one internal average with its value from the original, undisturbed image recovered 25 of 29 failures on two stored attacks. We then asked whether a second model could estimate that average from the attacked image alone. On 16 new images, both reconstruction methods, both ordinary ensembles and the individual classifiers passed the same 11 cases.

[What we tried, why we stopped and what to test next](#practical-lessons-for-researchers)

## 1. Motivation

### Research Context

A vision transformer collects information from patches of an image to classify the whole scene. An adversarial attack can change which patches receive attention, the information those patches carry, or both. Knowing which part of the computation changed could help identify where to intervene.

### Research Rationale

Our early experiments could often predict which images would fail. Changing the model to improve those predictions proved harder. We therefore separated three questions. Can we identify vulnerable decisions? Can we restore a decision if we know what the model saw before the attack? Can we make that repair when only the attacked image is available?

### Research Questions

- How reliably did local measurements of the decision boundary predict failure?
- Could changes to the model improve vulnerable decisions while preserving previously correct ones?
- How much of the lost classification margin could we recover by restoring attention weights or patch values?
- Did estimating missing information with a second model outperform simply averaging the two models’ scores?

### Hypothesis

If an attack mainly redirects attention, restoring the original attention weights should recover many decisions. If it changes information shared across patches, restoring their average value may help more. A second classifier could supply that information if its errors differ sufficiently from ViT-B’s and the two models encode compatible evidence. Both models could also lose the same evidence when they see the same perturbed pixels.

## 2. Research Approach

### Experimental Design

We first tested inexpensive changes to an adversarially trained ViT-B. We then compared internal states from paired clean and attacked images. Finally, we fixed a reconstruction rule and tested it on new classes. Only calibration and diagnostic comparisons used a matching clean image to estimate a correction.

A **clean prediction** is the model’s decision on the unperturbed image. An image **passed** a comparison if the model classified it correctly when clean and on every attack input included in that comparison. In pooled tests, every model faced the examples generated against every participating model. We count a recovery when a change turns a failure into a pass, and a loss when it does the reverse.

### Experimental Scope

| Component | Description |
|---|---|
| Models or systems | Singh ViT-B ConvStem and MIMIR Swin-L from RobustBench. Both are adversarially trained ImageNet classifiers. |
| Data sources | ImageNet-1K validation images. The local archive matched the published validation checksum. We excluded the 5,000 RobustBench image IDs from development and the small comparisons. |
| Sample selection | Initial groups of 64 and 128 images, smaller tests on distinct classes, 48 repeatedly studied images near the decision boundary, and a final unfiltered group of 16 new classes with one image each. |
| Baselines | Original ViT-B, simpler and equal-size weight changes, Swin-L alone, and two ordinary ensembles. |
| Experimental variables | Layer combinations, weight updates, attention weights, patch values and how the second classifier supplied information. |
| Controlled variables | We held the source image fixed within each comparison. A pixel channel in [0, 1] could change by at most 4/255 under the ℓ∞ threat model. Both classifiers received the same 224 × 224 crop. |
| Evaluation metrics | Clean top-1 correctness, paired gains and losses under attack, classification margin, failure ranking and error in reconstructing an internal state. |
| Validation strategy | Separate class groups for replication, paired comparisons on shared attacks, and fresh attacks through the full prediction rule. The final 16 images were selected independently of prediction quality. |

### Experimental Investigations

#### 1. Predicting which decisions would fail

**Objective.** Determine whether the classifier’s sensitivity to pixels adds information beyond its confidence.

**Rationale.** A high score for the correct class can coexist with a large response to a small change in the input.

**Method.** The margin is the correct class score minus the strongest competing score. A negative margin means another class wins. We divided this margin by the estimated maximum first-order change under the pixel budget, using the sum of the absolute pixel gradients. We ranked clean-correct images by this ratio and compared the ranking with outcomes under two 20-step Auto-PGD attacks.

**Controls.** We used the same images for confidence, margin and gradient-based scores. The outcome for this analysis came from attacks generated against the original ViT-B itself. We also checked the five highest-scoring incorrect classes as possible rivals.

**Observations.** Among 45 and 100 clean-correct images, the gradient-based score achieved AUROCs of 0.987 and 0.991, compared with 0.949 and 0.910 for confidence. AUROC measures how often a passing image ranks above a failing one, counting ties as half. Across both groups, seven images failed even though their estimated margin exceeded the predicted change. Checking five rivals reduced these misses to five and incorrectly flagged one passing image.

**Interpretation.** The score ranked vulnerability well on these images. A rival can change as the attack progresses, and the local estimate cannot guarantee a correct decision throughout the permitted pixel range.

#### 2. Turning a better margin into a correct decision

**Objective.** Test whether improving a vulnerability measure would prevent errors on other images.

**Rationale.** A larger margin can still leave the correct class behind a rival. An update can also help one image while harming another.

**Method.** We tested layer averaging, updates based on several competing classes, and changes to the transformer’s attention and feed-forward weights. For the last approach, we combined 16 directions derived from differences between clean and attacked gradients. We constrained the update to preserve the original worst stored margin of each passing calibration image.

**Controls.** We kept the layer blend fixed at 80% from block 12 and 20% from block 10 for the replication. We matched the size of the 16-direction update to controls, including one that protected clean margins alone. The layer tests used 20-step attacks. The weight tests used 12-step attacks, including an attack toward a specific rival.

**Observations.**

| Comparison | Original ViT-B passed | Modified model passed | Paired changes |
|---|---:|---:|---|
| Average predictions from blocks 10 and 12, first screen | 29/64 | 31/64 | Two gains |
| Same fixed average, independent check | 75/128 | 74/128 | One loss |
| Update based on five competing classes | 20/32 | 20/32 | No changes |
| Protected combination of 16 directions, new difficult images | 5/12 | 5/12 | No changes |

Two simpler updates in the 32-image comparison each recovered the same single image. One used the strongest rival and one held the estimated nearest rival fixed. A 40-step recheck preserved the difference on that image. On the 12 difficult images, the protected combination raised the worst standardized margin of all seven failures. All seven margins remained negative. Three of the five passing images lost margin.

**Interpretation.** The initial advantage of averaging did not repeat. Even preserving all 19 passing calibration margins on the stored attacks gave limited protection to the margins of new images.

#### 3. Separating attention weights from the information they carry

**Objective.** Identify which changes in the final transformer block accounted for lost margin.

**Rationale.** Attention weights determine how strongly a patch contributes. A patch’s value vector contains the information that gets combined. We can change either quantity while holding the other fixed.

**Method.** We reused the 48 calibration images, all correctly classified before attack and drawn from distinct classes. Each had two stored perturbations generated against ViT-B, one from a targeted iterative attack and one from a two-gradient search over five rivals. The same 29 images failed both. We replaced one component at a time with its counterpart from the matching clean image and recomputed the final decision.

**Controls.** To isolate shared information, we replaced only the average of the 196 patch values within each attention head, keeping each patch’s deviation from that average fixed. For example, adding the same vector to every patch shifts the average while preserving the differences between patches. We also tried a reference averaged over the other 24 classes in a two-way split.

**Observations.**

| Component restored from the matching clean image | Recovered out of 29 failures | Lost out of 19 previously passing images |
|---|---:|---:|
| Attention weights | 7 | 0 |
| Class token entering the final block | 13 | 0 |
| Patch deviations from their average | 9 | 2 |
| **Average patch value alone** | **25** | **0** |
| All attention values | 27 | 0 |

Restoring the matching patch average raised the number passing from 19 to 44. Substituting the average from unrelated classes recovered nine and lost eight. It also reduced clean correctness from 48 to 37.

**Interpretation.** The patch average carried information specific to the image. The matching clean copy supplied information a deployed classifier would ordinarily lack. The 25 recoveries measure the influence of an internal component under controlled replacement. They do not establish an achievable defense accuracy.

#### 4. Reconstructing the patch average from the attacked image

**Objective.** Test whether an independently trained Swin-L could supply the missing evidence at a cost comparable to an ordinary two-model ensemble.

**Rationale.** If combining the models’ decisions works equally well, there is little reason to add an internal reconstruction step.

**Method.** We tested a linear mapping from Swin-L features to the clean ViT-B patch average. A second method used differences between the models’ standardized class scores to adjust that average through ViT-B’s classifier and attention projections. Both methods preserved the relative differences between patches. We fitted each correction on half of the 48 development classes and evaluated it on the opposite half, then exchanged halves.

**Controls.** The ensembles averaged either raw scores or scores standardized within each image. Both ensembles and both reconstruction methods used one forward pass through each backbone. Reconstruction also repeated the final class-token calculation. On new images, we attacked each complete prediction rule with 10-step Auto-PGD using cross-entropy and difference-of-logits-ratio losses, with one matched random start per loss.

**Observations.** Across development halves, direct regression increased squared error in the projected internal state by 0.41%. The score-based correction reduced it by 0.52%. Both retained 19/48 passing images. We selected the score-based correction by reconstruction error and refitted it on all 48 classes before evaluating new images.

| Independent comparison | Clean correct | Passed all pooled attacks |
|---|---:|---:|
| ViT-B alone | 14/16 | 11/16 |
| Swin-L alone | 14/16 | 11/16 |
| Average raw scores | 14/16 | 11/16 |
| Average standardized scores | 14/16 | 11/16 |
| Reconstruct from score differences | 14/16 | 11/16 |
| Reconstruct directly from features, supplementary test | 14/16 | 11/16 |

The initial five methods passed exactly the same images. No case met the planned criterion for a longer recheck, which required a difference in pass status. We then attacked direct regression separately and expanded the shared pool from ten to twelve attack inputs per image. All six methods still agreed on which images passed.

**Interpretation.** The second encoder delivered no additional correct decisions under these attacks. The small reduction in development reconstruction error gave little reason to expect a large classification gain.

## 3. Findings

### Principal Results

| Investigation | Comparison | Key observation | Scientific interpretation |
|---|---|---|---|
| Failure prediction | Gradient-based ranking vs confidence | Higher observed AUROC in both groups | Local sensitivity helped identify vulnerable examples. |
| Weight changes | Margin improvement vs classification | Seven larger margins, zero recoveries on the 12-image test | Distance from the decision boundary mattered. |
| Internal restoration | Patch average vs attention weights | 25 vs 7 recoveries on the same 29 failures | Much of the lost evidence passed through the patch average. |
| Reconstruction | Two reconstruction rules vs ordinary ensembles | The same 11/16 passed every method | Neither reconstruction showed an advantage on new classes. |

### Trustworthy AI Assessment

| Dimension | Assessment |
|---|---|
| Reliability | The apparent layer-averaging gain reversed on the replication group. |
| Robustness | We measured resistance to specific bounded pixel attacks. Stronger attacks could uncover additional failures. |
| Generalizability | Tests used distinct classes within ImageNet. Other datasets, architectures and perturbation budgets remain open. |
| Explainability | Component replacement identified a pathway carrying lost evidence. The attack could have changed that evidence earlier in the network. |
| Fairness | We did not assess subgroup disparities. A single image per class cannot establish class-level reliability. |
| Privacy | The note reports aggregate results. We did not test memorization or privacy leakage. |
| Safety and security | A favorable vulnerability score still missed actual classification errors. It cannot serve as a safety guarantee. |
| Transparency | We distinguish stored attacks, clean-reference interventions and fresh attacks on complete models. |
| Accountability | We retained the original checkpoint. The pilot provided insufficient evidence to recommend a replacement. |

### Consistency and Uncertainty

The gradient score’s AUROC advantage over confidence had paired 95% bootstrap intervals of −0.018 to 0.111 and 0.027 to 0.147. We used 2,000 resamples within passing and failing groups, keeping each image’s scores together. These retrospective comparisons followed several exploratory tests.

Internal components interact. We therefore evaluated all 32 combinations of five components, splitting the values into the class token’s value, patch average and patch deviations. For each failure, we used the attack that reduced the original margin most and averaged each component’s contribution across all 120 restoration orders. The patch average accounted for a median **46.5% of the lost margin** across the 29 failures, with the middle half spanning 32.2% to 58.4%. It was the largest contributor on 21 images.

Only three of the final 16 images were initially correct and then failed under attack. The models had few opportunities to differ. Identical outcomes in this sample leave substantial uncertainty about their relative performance elsewhere.

### Scope of Evidence

The exploratory comparisons reused development images and varied in attack strength and sample selection. Counts are comparable within each test. Pooling them into one accuracy estimate would distort the result. Restoring clean activations can also create combinations that the model rarely encounters naturally.

In a separate run, the original ViT-B classified 3,815 of 5,000 RobustBench images correctly before attack (76.30%). We stopped the full AutoAttack evaluation before completion. We therefore report no local 5,000-image robust accuracy. An additional check of internal reconstruction error on the final 16 images stopped because of a tensor shape mismatch. The reported reconstruction errors come from the development halves. The independent results use the completed classification comparisons.

## 4. Research Contribution

### Scientific Insights

Restoring the patch average alone recovered 25 failures, close to the 27 recovered by restoring all attention values. The hardest step was estimating that state from the information still available. Using a reference from other classes showed the cost of discarding image-specific evidence, and the two-model comparison measured how much of it we could actually recover.

### Relationship to Existing Research

[DeepFool](https://arxiv.org/abs/1511.04599) motivates examining several locally approximated class boundaries. [WARP](https://arxiv.org/abs/2604.00938) explores constrained repair in language transformers. [Activation patching in vision transformers](https://arxiv.org/abs/2603.13652) provides a precedent for testing internal representations by replacement.

[Cross-model key and value transfer](https://arxiv.org/abs/2608.03893) inspired the regression test. [Model stitching research](https://proceedings.mlr.press/v202/balogh23a.html) shows why late-layer compatibility can reflect shared class information. We therefore compared internal reconstruction with score averaging under the same attack budget. Our evidence concerns this particular component and model pair. It does not establish priority for those methods.

### Trustworthy AI Implications

A useful diagnostic should identify what information a proposed intervention needs. Here the strongest result relied on access to an undisturbed version of the input. Testing the same idea without that information changed the practical conclusion.

### Practical lessons for researchers

**Before spending more compute, check whether the proposed fix can change a decision on a new image.** Our most informative tests compared the same images before and after an intervention, including images the original model already classified correctly.

#### What we tried and why we stopped

These are reasons to stop the specific variants we tested. The small samples leave open other versions of each idea.

| Approach | What limited it | A check worth doing first |
|---|---|---|
| Averaging predictions from two layers | Two gains in the first screen became one loss on new classes. The effect did not replicate. | Freeze the layer pair and mixing weight before trying a second set of classes. |
| Choosing weight updates with short attacks | In a separate 12-image test, a two-gradient check suggested a gain from 6 to 8 passes. Pooled Auto-PGD left both models at 6. One missed rival was outside the five classes we checked. | Re-attack apparent recoveries with an untargeted loss that can reach any class. |
| Protecting earlier successes while combining 16 weight directions | All seven failing margins rose, but even the failure closest to the boundary moved only from −0.118 to −0.104 in standardized units. The correct class still trailed. | Compare the size of each improvement with the gap it must close. Track losses among previous successes separately. |
| Changing how attention moves among nearby patches | On the 48-image diagnostic, restoring the clean attention proportions inside each 2 × 2 patch group while keeping its total weight fixed recovered 0/29 failures. Restoring all attention weights recovered 7/29. | Check which part of attention matters before designing a local smoothing rule. |
| Reconstructing the patch average | A matching clean reference recovered 25/29 failures. A reference from other classes cost 11 clean predictions. Using Swin-L gave no advantage over averaging scores on the 16 new images. | Compare the matching reference, an unrelated reference and an estimate available at inference. Report the clean cost of each. |

#### Directions still worth exploring

We would prioritize the following tests in order. These are open questions, and none has established a robustness gain.

1. **Where does the patch average first become unreliable?** Restore the clean patch average at one block at a time, then run the remaining blocks normally. Repeat on a second set of classes. A consistent recovery at an earlier block would give a more precise target for intervention. If the effect appears only at the end, the last block may simply collect errors introduced elsewhere.
2. **When does a second model have useful information to contribute?** On development images, count cases where ViT-B fails and the second model still passes the same attack pool. In our final 16 cases that count was zero. If one model wins every disagreement, test whether using it alone is sufficient. Keep a separate, unfiltered sample for the final comparison.
3. **Can a small correction preserve image-specific evidence?** Train a predictor on paired clean and attacked images to estimate how much to add back to the observed patch average. Compare it with predicting the whole clean average on held-out classes. Penalize changes on clean inputs. Advance only if the correction recovers more decisions than ordinary score averaging under fresh attacks through both models, without sacrificing clean accuracy.

**A low-cost stopping rule.** Use saved attacks to discard weak candidates. For promising candidates, attack the complete modified classifier, share the resulting inputs across controls and report recoveries and regressions separately. Reserve a larger evaluation for an advantage that repeats on unseen classes.

### Conclusion

The final patch average carried a substantial share of the observed margin loss. Neither estimator recovered enough of the missing evidence to improve decisions on the independent sample. We stopped this line of model modification and retained the original ViT-B.

## References

- Dataset and evaluation protocol — [ImageNet Large Scale Visual Recognition Challenge](https://arxiv.org/abs/1409.0575), [RobustBench](https://arxiv.org/abs/2010.09670) and [AutoAttack](https://arxiv.org/abs/2003.01690).
- Models — [Revisiting Adversarial Training for ImageNet](https://arxiv.org/abs/2303.01870) and [MIMIR](https://www.ndss-symposium.org/ndss-paper/mimir-masked-image-modeling-for-mutual-information-based-adversarial-robustness/).
- Decision boundaries and repair — [DeepFool](https://arxiv.org/abs/1511.04599) and [WARP](https://arxiv.org/abs/2604.00938).
- Internal representations — [Causal Attribution via Activation Patching](https://arxiv.org/abs/2603.13652), [Cross-Model KV Cache Transfer in LLM Families](https://arxiv.org/abs/2608.03893) and [On the Functional Similarity of Robust and Non-Robust Neural Representations](https://proceedings.mlr.press/v202/balogh23a.html).
