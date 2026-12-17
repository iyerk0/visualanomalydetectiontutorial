[⏮️ Part 1](../README.md#roadmap)

# Segment 1: The inspector's problem

**Goal:** understand what visual anomaly detection is, and why it needs its own techniques.

## A story to start with

Imagine your first day as a quality inspector at a glass bottle factory. A camera photographs every bottle on the conveyor belt, 10,000 a day. About 9,990 are fine. About 10 have something wrong: a chipped rim, a crack, a speck of dirt inside.

Your manager does **not** hand you a catalog of every possible defect. Instead, you watch hundreds of good bottles go by. After a while you just *know* what a good bottle looks like. When a bad one appears it jumps out at you, even if you have never seen that exact kind of damage before.

Visual anomaly detection automates exactly this skill: **learn what normal looks like, then notice anything that doesn't fit.**

## What counts as an "anomaly"?

An anomaly is anything that deviates from normal appearance. The system never needs to name it.

| Domain | Normal | Anomalies |
| --- | --- | --- |
| Manufacturing | A clean, intact part | Scratch, crack, dent, contamination, missing or misplaced component |
| Medical imaging | Scans of healthy tissue | Tumors, lesions |
| Infrastructure | Intact roads, bridges, pipes | Cracks, corrosion, leaks |
| Agriculture | Ripe, undamaged produce | Bruises, mold, rot |

This tutorial uses industrial inspection, because that is where the best public datasets and benchmarks are. The ideas carry over to the other domains.

## Why not just train an ordinary image classifier?

You already know how to train a cat-vs-dog classifier: collect thousands of photos of each class and train. Anomaly detection breaks that recipe in three ways.

1. **Defects are rare.** At 1 bad part in 1,000, collecting 1,000 defect photos means inspecting a million parts.
2. **Defects are unpredictable.** A classifier trained on "scratch" and "dent" has never seen a "glue drip", so it may call a glue drip "good". New defect types appear all the time.
3. **Defects are tiny.** A hairline scratch can cover 0.1% of the image. It barely changes the overall look of the picture.

The picture below shows the second problem. A classifier draws its line between the classes it has seen, so a brand-new defect type can land on the "good" side. An anomaly detector draws a fence around normal, so anything outside it is flagged.

![A classifier can call an unseen defect good; an anomaly detector flags anything outside normal](../assets/diagrams/classifier-vs-detector.svg)

| | Ordinary classifier | Anomaly detector |
| --- | --- | --- |
| Training data | Many examples of every class | Only good examples |
| What it learns | The boundary between classes it has seen | What "normal" looks like |
| A defect type it has never seen | Often misclassified as one of the known classes | Flagged, because it isn't normal |
| Output | A class label | A "weirdness" score, plus where the weirdness is |

**Analogy:** a classifier is like a bird-watcher with a field guide: great at naming the species in the book, lost when a new one shows up. An anomaly detector is like a farmer who knows their own field so well that *anything* unusual stands out.

## Two questions every system answers

1. **Detection:** is this image bad? One yes/no answer, or one score, per image.
2. **Localization:** *where* is the problem? A heatmap that lights up the defective pixels.

Localization matters in practice. An operator trusts the system far more when it circles the chip on the rim. Engineers also use the location to find the root cause (for example, "the dents are always near the clamp").

## Check yourself

1. Why can't we simply photograph defects and train a classifier?
2. A model was trained on labeled "scratch" and "crack" examples. A part arrives with a *missing screw*. What is likely to happen?
3. Why is "where" as important as "whether"?

<details>
<summary>Answers</summary>

1. Defects are too rare to collect in bulk, and new types keep appearing.
2. It probably calls the part "good". A missing screw looks like neither a scratch nor a crack, and the classifier only knows those two kinds of bad.
3. Operators trust a system that shows its evidence, engineers need the location to fix the root cause, and tiny defects are only convincing when pointed at.

</details>

---

| | **Next:** if we can't learn from defects, we have to learn from normal. [Segment 2: Learn normal, score surprise ⏭️](02-learn-normal-score-surprise.md) |
|:---|---:|
