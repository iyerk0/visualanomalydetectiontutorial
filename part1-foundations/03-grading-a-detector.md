[⏮️ Part 1](../README.md#roadmap)

# Segment 3: Grading a detector

**Goal:** understand the four numbers in every results table, using small worked examples.

Scores have no fixed scale (Segment 2), so we need metrics that do **not** depend on a threshold. They all ask one question: *does the model rank bad things above good things?*

## Metric 1: Image AUROC — "can it tell bad images from good ones?"

**Plain-English definition:** pick one defective image and one good image at random. AUROC is the chance that the defective one gets the higher score. 1.0 is perfect; 0.5 is a coin flip.

**Worked example.** Three good images and two defective ones get these scores:

| Image | Truth | Score |
| --- | --- | --- |
| A | Good | 0.2 |
| B | Good | 0.3 |
| C | Good | 0.6 |
| D | Defective | 0.5 |
| E | Defective | 0.9 |

There are 2 × 3 = 6 (defective, good) pairs. E beats all three good images (3 wins). D beats A and B but loses to C (2 wins). AUROC = 5 / 6 ≈ **0.83**.

The same number is the area under the **ROC curve**. Walk down the images from the highest score: each defective image steps the curve up, and each good image steps it to the right.

![ROC curve for the five-image example with all five image points labeled; the area under it is 5/6](../assets/diagrams/roc-example.svg)

Notice that no threshold appeared anywhere. That is the point.

## Metric 2: Pixel AUROC — "does the heatmap light up the right pixels?"

The same idea, but every **pixel** is a sample: defect pixels should score higher than normal pixels.

**The catch:** big defects contain many pixels, so they dominate. Imagine a test set with:

- one large stain covering 50,000 pixels, which the model finds perfectly;
- one hairline scratch covering 200 pixels, which the model misses completely.

The model has correctly ranked 50,000 of 50,200 defect pixels (99.6%). Pixel AUROC stays near-perfect, even though half the *defects* were missed. That's why pixel AUROC is often 98% or higher and looks inflated.

> **💡 Think! Why might a model completely miss a hairline scratch?**
>
> The example above is made up to show the metric's blind spot, but real models do miss hairlines, for four main reasons:
>
> 1. **Downsizing:** MVTec photos (about 1,000 px across) are shrunk to 224 px, so a 2-pixel scratch becomes less than a pixel wide.
> 2. **A coarse grid:** each patch covers about 8 × 8 pixels, so a thin line is a small part of its patch's description.
> 3. **Smoothing:** the averaging and blurring steps (Segments 9 and 11) smear it out further.
> 4. **Look-alikes:** a faint line can resemble a normal reflection, so it finds a close "twin" among the normal patches.
>
> The usual fixes are higher resolution, cutting the image into tiles, and less blurring.

## Metric 3: AUPRO — "does it find small defects too?"

**PRO** stands for *per-region overlap*. It gives **every defect region one equal vote**, however big or small.

1. Pick a threshold and mark every pixel above it as "defect".
2. For each separate defect region in the masks, compute the fraction of its pixels that got marked.
3. Average those fractions over all regions. That is the PRO at this threshold.

In the example above, the stain scores 1.0 and the scratch scores 0.0, so PRO = **0.5**: an honest "found one of two defects".

![A missed hairline scratch barely dents pixel AUROC but halves PRO](../assets/diagrams/pixel-vs-pro.svg)

**AUPRO** repeats this over many thresholds and takes the area under the curve of PRO against the false-positive rate on normal pixels. It stops at a false-positive rate of 30%, because past that point the heatmap lights up so much of the image that it is useless. The area is then divided by 0.3, so a perfect score is 1.0. You will draw this curve yourself in Segment 12.

## Metric 4: F1-max — "how good is it at the best single threshold?"

AUROC tells you about ranking, but on the factory floor you use **one** threshold. F1 balances precision ("of what I flagged, how much was really bad?") and recall ("of the bad, how much did I flag?"). **F1-max** is the best F1 over all possible thresholds. It is optimistic, because in real life you don't know the perfect threshold in advance.

## Summary

| Metric | Question it answers | Blind spot |
| --- | --- | --- |
| Image AUROC | Can it rank bad images above good ones? | Says nothing about *where* |
| Pixel AUROC | Does the heatmap rank defect pixels above normal pixels? | Dominated by large defects |
| AUPRO | Does it find each defect region, big or small? | More work to compute |
| F1-max | How good is it at the best single threshold? | Assumes you picked that threshold perfectly |

![Cheat sheet of four metrics: image AUROC ranks defective images against good ones, pixel AUROC scores individual pixels, AUPRO gives each defect region equal weight, and F1-max finds the best precision–recall balance at one threshold.](../assets/infographics/metrics-cheatsheet.svg)

For scale on the standard benchmark (MVTec AD): the PatchCore baseline you will build reaches about 99.2% image AUROC, 98.1% pixel AUROC and 94.4% AUPRO in its official code release. The 2025 method in Part 3, Dinomaly, reaches 99.6% image AUROC and 94.8% AUPRO with one model for all products.

## Check yourself

1. Good images score 0.1, 0.4 and 0.5; defective images score 0.45 and 0.8. What is the image AUROC?
2. A paper reports 98% pixel AUROC but only 77% AUPRO for one product. What does that tell you?

<details>
<summary>Answers</summary>

1. 0.8 beats all three good images (3 wins); 0.45 beats 0.1 and 0.4 (2 wins). 5 / 6 ≈ 0.83.
2. The model finds the large defects well but misses many of the small ones. Pixel AUROC hides that; AUPRO exposes it.

</details>

---

| [⏮️ Segment 2: Learn normal, score surprise](02-learn-normal-score-surprise.md) | **Next:** to score regions at all, we need a way to describe them with numbers. [Segment 4: Describing each patch ⏭️](04-describing-each-patch.md) |
|:---|---:|
