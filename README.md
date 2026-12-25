# Sanchit Gupta

My research in **Trustworthy AI** focuses on model robustness in computer vision and malware detection.

[Internship projects](#internship-projects) · [Research and publications](#research-and-publications) · [Education](#education)

## Internship projects

Choose a project to open its guide.

### [Face Verification · Adversarial Robustness](https://github.com/cssanchit/Intern-Project-Trustworthy-AI-Face-Verification)

**How do you decide whether two photos show the same person?** Compare face embeddings with cosine similarity. Explore how the match threshold and small image changes affect errors. The dataset exercise requires approval.

### [GenAI Basics](https://github.com/cssanchit/Intern-Project-Trustworthy-AI-GenAI)

**How does a language model turn text into a prediction?** Start with tokens, embeddings and attention. Use Colab to explore generation, retrieval, BERT, LoRA and explanations. The optional safety module requires approval.

### [Advanced GenAI · Model Interpretability](https://github.com/cssanchit/Intern-Project-Trustworthy-AI-GenAI/blob/main/advanced/model-diffing/MODEL_INTERPRETABILITY.md)

**What changed inside a model after fine-tuning?** Compare GPT-2 predictions before and after fine-tuning, trace a change inside the model and test your own explanation. Work through nine Colab labs in three milestones and design an independent study at your own pace.

## Research and publications

### Open Research Notes

*Experiments, negative results, scientific insights and open questions in Trustworthy AI.*

- [Can a second model repair adversarial errors in ViT-B?](https://github.com/cssanchit/cssanchit/blob/main/research-notes/vit-adversarial-robustness.md)
- [When genuine faces trigger deepfake detectors](https://github.com/cssanchit/cssanchit/blob/main/research-notes/deepfake-detector-reliability.md)

[Browse all notes](https://cssanchit.github.io/cssanchit/research-notes/) · [JSON index](https://cssanchit.github.io/cssanchit/research-notes/index.json) · [RSS feed](https://cssanchit.github.io/cssanchit/research-notes/feed.xml) · [Research note template](https://github.com/cssanchit/cssanchit/blob/main/research-notes/TEMPLATE.md)

### Face verification robustness

Can an adversarial change to a face image transfer from one verification model to another?

**FaceSM: Improving Transferable Adversarial Attacks via Source-Separated and Mirror-Fused Objectives for Face Verification**<br>
Sanchit Gupta, Vishakha Agrawal, Pratishtha Jaiswal, Ananya Jain<br>
[ICISS 2026](https://iciss.in/) · [<img src="assets/icons/paper.svg" width="16" height="16" alt="" align="absmiddle"> Springer LNCS proceedings](https://link.springer.com/book/9783032496164) · [<img src="assets/icons/github.svg" width="16" height="16" alt="" align="absmiddle"> Code](https://github.com/cssanchit/face-recognition-transfer-attacks)<br>
<sub><em>In our tests, FaceSM improved transfer to unseen models for both general-purpose and face-specific attacks at the same perturbation budget.</em></sub>

### Image classification robustness

How does classification change when only the object region is distorted?

[**ImageNet-LC: A Benchmark for Object-Centric Robustness Under Localized Corruptions**](https://doi.org/10.1007/978-3-032-31397-3_26)<br>
Sanchit Gupta, Subrat Kumar Swain, Mayank Taneja, Muskan Singh, Nishtha Gupta, Nikunj Aggarwal, Vireshwar Kumar<br>
[ICPR 2026](https://icpr2026.org/) · [<img src="assets/icons/paper.svg" width="16" height="16" alt="" align="absmiddle"> Springer LNCS](https://link.springer.com/chapter/10.1007/978-3-032-31397-3_26) · [<img src="assets/icons/github.svg" width="16" height="16" alt="" align="absmiddle"> Code](https://github.com/muskanny/ImageNet-LC) · [<img src="assets/icons/data.svg" width="16" height="16" alt="" align="absmiddle"> Dataset](https://www.kaggle.com/datasets/sanchitgupta10/imagenet-pc)<br>
<sub><em>Across seven localized corruptions, we found failures that ImageNet-C missed and saw changes in how CNNs and vision transformers ranked.</em></sub>

### Malware detection

Can repeated rounds of adversarial training help a malware detector recognize modified samples?

[**REMEDII: Robust Malware Detection with Iterative and Intelligent Adversarial Training**](https://doi.org/10.1007/978-3-031-80020-7_14)<br>
Sanchit Gupta, Vireshwar Kumar<br>
[ICISS 2024](https://iciss.isrdc.in/2024/) · [<img src="assets/icons/paper.svg" width="16" height="16" alt="" align="absmiddle"> Springer LNCS](https://link.springer.com/chapter/10.1007/978-3-031-80020-7_14) · [<img src="assets/icons/github.svg" width="16" height="16" alt="" align="absmiddle"> Code](https://github.com/cssanchit/REMEDII-Malware-Detection)<br>
<sub><em>Against the GAN-based attacks we tested, REMEDII achieved over 85% robustness with less than a 2% drop in accuracy on benign files.</em></sub>

### Earlier publications

[**Characterizing and Classifying Android Malware: A High-Level Feature Approach**](https://doi.org/10.1109/IQ-CCHESS56596.2023.10391357)<br>
Mahaveer Prasad, Sanchit Gupta, Sarvjeet Kaur<br>
iQ-CCHESS 2023 · [<img src="assets/icons/paper.svg" width="16" height="16" alt="" align="absmiddle"> IEEE Xplore](https://ieeexplore.ieee.org/document/10391357/)<br>
<sub><em>We could classify Android malware using high-level descriptions of app behavior.</em></sub>

[**LFSR Next Bit Prediction through Deep Learning**](https://doi.org/10.54060/JIEEE/002.02.022)<br>
Sanchit Gupta, Priyansh Singh, Noopur Shrotriya, Tanvi Baweja<br>
*Journal of Informatics Electrical and Electronics Engineering*, 2021 · [<img src="assets/icons/paper.svg" width="16" height="16" alt="" align="absmiddle"> A2Z Journals](https://jieee.a2zjournals.com/index.php/ieee/article/view/49) · <sub>Best Paper Award, ICAI 2021</sub><br>
<sub><em>In the LFSR experiments, the neural network needed fewer observed bits for training when we augmented the training data.</em></sub>

[**Malware Detection in PDF and Office Documents: A Survey**](https://doi.org/10.1080/19393555.2020.1723747)<br>
Priyansh Singh, Shashikala Tapaswi, Sanchit Gupta<br>
*Information Security Journal: A Global Perspective*, 2020 · [<img src="assets/icons/paper.svg" width="16" height="16" alt="" align="absmiddle"> Taylor & Francis](https://www.tandfonline.com/doi/full/10.1080/19393555.2020.1723747)<br>
<sub><em>The survey traced risks in both formats to embedded content and to flaws in the software that opens the files.</em></sub>

[**Malware Characterization Using Windows API Call Sequences**](https://doi.org/10.13052/2245-1439.741)<br>
Sanchit Gupta, Harshit Sharma, Sarvjeet Kaur<br>
*Journal of Cyber Security and Mobility*, 2018 · [<img src="assets/icons/paper.svg" width="16" height="16" alt="" align="absmiddle"> River Publishers](https://journals.riverpublishers.com/index.php/JCSANDM/article/view/5309)<br>
[SPACE 2016](https://doi.org/10.1007/978-3-319-49445-6_15) · [<img src="assets/icons/paper.svg" width="16" height="16" alt="" align="absmiddle"> Springer LNCS](https://link.springer.com/chapter/10.1007/978-3-319-49445-6_15)<br>
<sub><em>We found distinctive patterns of Windows API calls in each of the five malware categories we studied.</em></sub>

[**Impact of Machine Learning Algorithms on Analysis of Stream Ciphers**](https://doi.org/10.1109/ICM2CS.2009.5397953)<br>
Shri Kant, Naveen Kumar, Sanchit Gupta, Amit Singhal, Rachit Dhasmana<br>
ICM2CS 2009 · [<img src="assets/icons/paper.svg" width="16" height="16" alt="" align="absmiddle"> IEEE Xplore](https://ieeexplore.ieee.org/document/5397953/)<br>
<sub><em>The prediction results we saw on simpler generators did not carry over to the eSTREAM generators we tested.</em></sub>

## Education

- M.Tech, Computer Science and Engineering — Indian Institute of Technology Delhi
- B.Tech, Computer Science and Engineering — National Institute of Technology Hamirpur
