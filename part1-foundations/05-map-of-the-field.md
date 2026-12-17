[⏮️ Part 1](../README.md#roadmap)

# Segment 5: A map of the field

**Goal:** a mental map of the field, so that any paper you read slots into place.

All methods follow the same four-step recipe from Segment 2:

1. 🧩 **Describe** each image region.
2. 🧠 **Remember normal** from good training images.
3. 🔍 **Measure surprise** for each region in a new image.
4. 🚦 **Decide** whether its score crosses a threshold.

Methods differ mainly in **how they measure surprise**. Six basic approaches define six families; unified models form a seventh family, grouped by their goal rather than their mechanism.

![Every family is a different way of measuring surprise](../assets/diagrams/families.svg)

Read each row as "measure surprise by ___, and you get family ___". The analogies below explain each row.

## The seven families, each with an analogy

**1. Memory bank: "the photo album."**
Keep a photo album of every good patch you've seen. For each new patch, find its most similar photo in the album. If even the best match is a poor match, the patch is anomalous. No training needed, and very strong. You will build this one (PatchCore) in Part 2.

**2. Image reconstruction: "the sketch artist."**
An artist has only ever drawn good bottles. Show them a chipped bottle and ask them to redraw it, and they draw a perfect bottle. Compare the drawing with the photo: the difference is the defect. In ML terms, an autoencoder (or a GAN, or a diffusion model) learns to rebuild normal images, and the **reconstruction error** is the anomaly map.
*The catch:* a talented artist starts redrawing the chip too. This "copying the defect" problem is called **over-generalization** or **identity mapping**. Remember it: Dinomaly (Part 3) is built to fix it.

**3. Student–teacher: "the apprentice."**
An apprentice (a small student network) learns to imitate a master (a frozen pretrained teacher), but only on good parts. On a defect, which the apprentice never practiced on, the two disagree, and their disagreement is the anomaly score. Fast at inference time.

**4. Normalizing flows: "the statistician."**
A statistician learns exactly how *likely* every normal feature is. A feature with very low likelihood is anomalous. Principled, but trickier to train.

**5. Synthetic anomalies: "the fire drill."**
You have no real defects, so you fake them: paint scratches and paste random blobs onto good images, then train a detector to find them. It only works as well as the fake defects resemble real ones.

**6. Zero- and few-shot vision-language models: "describe it in words."**
Models such as CLIP connect images and text. Ask "how much does this patch look like *a photo of a damaged screw*?" and you need no training images at all. Convenient, but less accurate than the methods above.

**7. Unified multi-class: "one inspector for the whole factory."**
Not a new scoring mechanism, but a harder goal: one model for many products. More variety makes reconstruction models even better at copying defects, so these methods need tricks to stay "picky".

## At a glance

| Family | How it measures surprise | Strengths | Weaknesses | Example methods |
| --- | --- | --- | --- | --- |
| Memory bank | Distance to the nearest normal patch | No training; very strong; simple | Memory grows with data; one bank per product | PaDiM, PatchCore, AnomalyDINO |
| Image reconstruction | Error between the image and its rebuild | Intuitive; heatmap for free | Learns to copy defects too; diffusion is slow | Autoencoder, GANomaly, DiffusionAD |
| Student–teacher | Disagreement between two networks | Fast; good localization | The student may imitate defects too | STFPM, Reverse Distillation, EfficientAD |
| Normalizing flows | Low likelihood of a feature | Principled scores | Finicky training | CFlow, FastFlow, MSFlow |
| Synthetic anomalies | A classifier trained on fake defects | Learns explicit "defect-ness" | Only as good as the fakes | CutPaste, DRAEM, SimpleNet, GLASS |
| Zero/few-shot VLM | Similarity to text prompts or a few references | Little or no data needed | Lower accuracy; sensitive to prompt wording | WinCLIP, AnomalyCLIP, AdaCLIP, AnomalyVFM |
| Unified multi-class | Any of the above, one model for all products | One model to deploy | Historically lagged per-product models | UniAD, MambaAD, Dinomaly |

## Where the field stands at the end of 2026

- **The classic benchmark is nearly solved.** On MVTec AD, top methods are within about one percentage point of each other.
- **Foundation-model features won.** The leading methods (Dinomaly, Dinomaly2, AnomalyDINO, INP-Former) all build on DINOv2-style backbones.
- **The action has moved** to unified models, zero-shot models and harder datasets such as MVTec AD 2, where state-of-the-art methods still score below 60% AU-PRO.

## Your path through this tutorial

1. **PatchCore** (memory bank, 2022): the simplest strong method, and the baseline everyone compares against. *Part 2.*
2. **DINOv2 features** (AnomalyDINO-style): see why better "eyes" change everything. *Part 3.*
3. **Dinomaly** (CVPR 2025): reconstruction of *features* instead of pixels, with tricks that stop it copying defects. It was the first unified model to match per-product models. *Part 3.*

## Check yourself

Without scrolling up, put each method in its family: PatchCore, EfficientAD, FastFlow, DRAEM, WinCLIP.

<details>
<summary>Answers</summary>

PatchCore: memory bank. EfficientAD: student–teacher. FastFlow: normalizing flow. DRAEM: synthetic anomalies (with a reconstruction branch). WinCLIP: zero-shot vision-language.

</details>

---

## Part 1 recap

![Five-step recap of visual anomaly detection: defects are rare and unpredictable; learn normal from good images; describe image patches with pretrained features; measure surprise against normal patches; and grade the detector with image AUROC, pixel AUROC, AUPRO, and F1-max.](../assets/infographics/part1-recap.svg)

## Private-domain data: what if the model has never seen your product?

If your products or process are private, do not count on a public pretrained model having seen them. Most anomaly-detection approaches can still learn from representative good images collected on your own line. Their fit depends on how much they rely on pretrained features and how well your examples cover normal variation.

| Approach | Private-domain fit |
| --- | --- |
| Memory bank | Often strong with representative normal images from each product: the bank reflects your domain. The pretrained feature extractor can still struggle with unfamiliar materials or imaging. |
| Image reconstruction | Strong when trained on normal images from your line; public exposure and defect labels are not required. Watch for the model learning to rebuild defects too. |
| Student–teacher | Conditional: the student learns private normal data, but the frozen pretrained teacher must provide useful features for your materials. |
| Normalizing flows | Good when fit on representative normal features from your line; performance still depends on the feature extractor and coverage of normal variation. |
| Synthetic anomalies | Good if you can create realistic fake defects on private normal images. Generic synthetic marks may not resemble your actual failures. |
| Zero-/few-shot vision-language | Risky in zero-shot if products are private or specialized: public image-text pretraining may not recognize them. Reference examples or domain adaptation can help, but test on your data. |
| Unified multi-class | Useful for one model across several products if private normal examples represent each one. It does not eliminate the need for product-specific data; high diversity can make training harder. |

---

| [⏮️ Segment 4: Describing each patch](04-describing-each-patch.md) | **Next:** enough ideas; let's build the simplest strong method and run it on real data. [Part 2: open the PatchCore notebook ⏭️](../notebooks/part2-patchcore.ipynb) |
|:---|---:|
