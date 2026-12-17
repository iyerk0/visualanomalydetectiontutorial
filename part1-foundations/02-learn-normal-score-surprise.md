[⏮️ Part 1](../README.md#roadmap)

# Segment 2: Learn normal, score surprise

**Goal:** learn the four-step recipe that almost every method follows, and the vocabulary that goes with it.

## Train on good images only

The standard setting is called **one-class** (or **unsupervised**) anomaly detection:

- **Training set:** only good ("normal" or "nominal") images. No labels, no defects.
- **Test set:** a mix of good and defective images, plus masks showing where each defect is.
- Test labels and masks are used **only for grading**, never for training.

**Analogy:** a bank teller who has handled thousands of real banknotes can feel a counterfeit instantly. They never studied counterfeits; they studied the real thing.

> **💡 Think! A screw appears in a never-seen orientation—will the model call it defective?**
>
> Probably yes, and that would be a false alarm. These models only know "looks like training" versus "doesn't", so they can't tell a new pose from a defect. Pretrained features aren't rotation-invariant: a downward-pointing screw's patches (head shading, thread angle) may have no close normal twin, so its score rises. How much depends on how similar "down" looks to "up" flipped.
>
> Three fixes: include every orientation in the training images; use rotation augmentation; or rotate each part to a fixed pose before inspecting it. This is exactly why MVTec AD's *screw* category is hard (Segments 13 and 19).

## The four-step recipe

Every method in this tutorial is a variation of these four steps:

1. **Describe.** Turn each small region of the image into numbers that capture what it looks like (Segment 4 explains how).
2. **Remember normal.** From the training images, build a model of what normal descriptions look like.
3. **Measure surprise.** For a new image, measure how far each region is from normal. That gives an **anomaly score** per region.
4. **Decide.** Compare the score with a **threshold**: above it means "defect".

![The four-step recipe: learn normal once, then measure surprise on every new image](../assets/diagrams/recipe.svg)

Steps 1 and 2 run once, on good images only. Steps 1, 3 and 4 run on every new image, and the anomaly map comes out of step 3 for free. Methods differ mainly in steps 2 and 3: *how* they remember normal, and *how* they measure distance from it.

## Scores, heatmaps and image scores

The region scores, laid out on the image grid and enlarged to image size, form the **anomaly map** (or heatmap).

- **Anomaly score:** a number where higher means "weirder". It is *not* a probability. A score of 0.7 means nothing on its own; it only means something compared with other scores.
- **Image score:** usually the **maximum** of the heatmap (or the mean of its hottest 1% of pixels).

Why the maximum and not the average? A bottle with one chip is a bad bottle, even if 99% of it is perfect.

**Worked example.** A heatmap has 100 regions. 99 score 0.1; one, on the chip, scores 0.9.

| Pooling | Image score | Verdict at threshold 0.5 |
| --- | --- | --- |
| Mean | 0.108 | "Good" (wrong) |
| Max | 0.9 | "Defect" (right) |

## The threshold is a trade-off dial

Good and defective parts produce overlapping ranges of scores, so no threshold is perfect. Wherever you put the line, some defects slip under it, or some good parts land above it.

![Moving the threshold trades escapes against false alarms](../assets/diagrams/threshold-tradeoff.svg)

| Threshold | Defects caught | False alarms | When you'd want it |
| --- | --- | --- | --- |
| Low | More | More | Safety-critical parts: a missed defect is very costly |
| High | Fewer | Fewer | Cheap parts: false alarms waste people's time |

In factories the costs are lopsided. A defect that reaches a customer (an **escape**) usually costs far more than a good part sent to a person for a second look (a **false alarm**).

## Four settings you will hear about

| Setting | Training data | Example use |
| --- | --- | --- |
| Class-separated | Hundreds of good images, **one model per product** | The classic benchmark setting |
| Unified (multi-class) | Good images of many products, **one model for all** | One inspector for a whole factory |
| Few-shot | Only 1–10 good images | A new product line with almost no history |
| Zero-shot | No images; just a text description such as "screw" | Instant start, lower accuracy |

This tutorial builds class-separated models first (Part 2), then a unified one (Part 3).

## Check yourself

1. Are defect labels used during training?
2. Why is an anomaly score not a probability?
3. A heatmap is cool everywhere except one small hot spot. Which pooling would you use for the image score, and why?

<details>
<summary>Answers</summary>

1. No. They are only used to grade the model on the test set.
2. It is just a distance from normal, with no fixed scale. Different models, and even different products, give scores on different scales.
3. Max (or the mean of the top 1%). Averaging would dilute the one small defect until it disappears.

</details>

---

| [⏮️ Segment 1: The inspector's problem](01-the-inspectors-problem.md) | **Next:** we have scores, but how do we know if a detector is any good? [Segment 3: Grading a detector ⏭️](03-grading-a-detector.md) |
|:---|---:|
