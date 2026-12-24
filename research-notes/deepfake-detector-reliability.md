# When genuine faces trigger deepfake detectors

*Image-level face forgery detection · December 2026*

**Summary.** We measured how face synthesis, resizing and texture affect deepfake detector decisions. GenD frequently flagged synthesized faces even when identity stayed the same. On genuine photographs, changing fine detail around the face also altered how often GenD flagged an image.

## Motivation

A high deepfake score can reflect several changes to an image. We wanted to distinguish the effects of replacing a person’s identity, generating the same person’s face and processing a genuine photograph. We also examined how those effects travel through a detector and how much they vary between images.

## Approach

We evaluated GenD, a vision transformer, and DFDS, an EfficientNet classifier, on face crops from FFHQ, FaceForensics++ and Celeb-DF. We compared multiple versions of each image so that the person and scene stayed fixed while the processing changed.

We used SimSwap and InSwapper to separate face alignment, synthesis and identity replacement. In separate tests, we varied the location of resizing, changed the arrangement of fine detail around the face and measured how selected internal model components influenced the resulting scores.

## Findings

### GenD responded to synthesis even when identity stayed the same

We processed the same 14 genuine faces through both generators. Each pipeline included a version that generated the original person’s face using their own identity.

| Images flagged by GenD | SimSwap | InSwapper |
|---|---:|---:|
| Genuine original | 2/14 | 2/14 |
| Face aligned and pasted back | 5/14 | 6/14 |
| Face generated with the same identity | 11/14 | 14/14 |
| Face generated with a different identity | 13/14 | 14/14 |

With InSwapper, GenD flagged every generated face in both identity conditions. With SimSwap, changing identity added two flags. In this sample, the flag alone provided little information about whether someone’s identity had been replaced.

### The arrangement of fine detail affected false alarms

We changed texture in the left and right quarters of each genuine image. The central pixels stayed identical across versions. Within each edited strip, we matched both the amount of detail at each spatial frequency and the size of the change at that frequency. We then compared coordinated and randomized changes in how those details lined up.

| Genuine images | Change in GenD false-alarm rate from coordinated to randomized texture |
|---|---:|
| 48 FFHQ photographs | +45.8 percentage points |
| 80 FaceForensics++ frames, one per video | +11.9 percentage points |
| 80 Celeb-DF frames | +12.5 percentage points |

On FFHQ, the rate rose from **41.7% to 87.5%**. Both rates describe edited images and average two versions per condition. The effect varied across samples. An earlier set of 48 Celeb-DF frames showed no clear difference.

### Internal responses depended on image region

In GenD, changing early image-patch updates affected detection more than changing the token that summarizes the image. Later attention and feed-forward layers both contributed to the texture response.

In DFDS, we reduced the influence of channels that responded strongly to image processing. Among 41 genuine frames, false alarms after central resizing fell from **31 to 24**. On the same frames with only the outer region resized, false alarms rose from **9 to 20**. The overall effect of the intervention depended on where the image was processed.

### Group averages and individual responses differed

We used measurements from untouched images to predict how much each detector’s score would change after texture editing. On FaceForensics++, the correlation between predicted and observed GenD score changes was **−0.03** (95% interval −0.22 to 0.21). A single measure of image detail gave lower average prediction error than the full feature set in all seven detector–dataset comparisons.

For DFDS, the correlation was 0.49 across pooled datasets and 0.13 after subtracting each dataset’s average from predictions and observations. Differences between image sources accounted for much of the apparent predictability.

## Contribution

The study quantified how much detector decisions varied with synthesis, texture arrangement and the location of image processing. The matched comparisons distinguished sensitivity to synthesis from evidence of identity replacement and showed how a measurable shift across a collection can coexist with substantial uncertainty about individual images. The reported rates describe the tested face crops, edits and detector versions.
