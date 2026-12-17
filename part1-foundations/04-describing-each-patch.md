[⏮️ Part 1](../README.md#roadmap)

# Segment 4: Describing each patch

**Goal:** understand how a network "describes" each small region of an image. This is step 1 of the recipe, and the foundation of every method that follows.

## Idea 1: look at patches, not whole images

A scratch covering 0.1% of an image barely changes the image as a whole. So instead of judging the whole picture, modern methods cut it into a grid of small regions called **patches**, and judge each one separately.

**Analogy:** proofreading. You don't spot a typo by glancing at the shape of a whole page; you read word by word.

## Idea 2: compare descriptions, not raw pixels

Comparing raw pixel values is a poor way to judge similarity:

| Change between two photos | Pixel difference | Is it a defect? |
| --- | --- | --- |
| Bottle shifted 2 pixels to the left | Huge | No |
| Slightly brighter lighting | Huge | No |
| A 1 mm chip on the rim | Tiny | **Yes** |

We need a description that ignores harmless changes (position, lighting) but reacts to real damage. That description is called a **feature** (or **embedding**): a list of numbers that summarizes what a patch looks like.

## Where features come from: borrowed eyes

We don't design features by hand. We borrow them from a network that was pretrained on a big generic dataset, such as ImageNet's 1.2 million photos. While learning to recognize dogs and cars, that network picked up a general visual vocabulary.

Inside such a network, each layer describes the image at a different level:

| Layer depth | What it responds to | Useful for us? |
| --- | --- | --- |
| Early | Edges, colors, simple gradients | Too literal: reacts to noise and lighting |
| **Middle** | **Textures, small parts, shapes** ("curved shiny edge", "thread pattern") | **Just right: sees scratches, ignores trivia** |
| Late | Whole-object concepts ("this is a bottle") | Too abstract: a chipped bottle is still "a bottle" |

So we take the **middle layers**. The network stays **frozen**: we never train it; we only read its outputs.

## What that looks like in numbers

In Part 2 you will feed a 224 × 224 image into a network called WideResNet-50 and read two of its middle layers:

- The output is a **28 × 28 grid**, so the image is described by **784 patches**.
- Each grid cell covers roughly an 8 × 8 pixel area (224 / 28 = 8), plus some context around it.
- Each patch is described by **1,536 numbers**.

![One image becomes 784 patch descriptions, read from the network's middle layers](../assets/diagrams/feature-pipeline.svg)

So one image becomes a stack of 784 vectors, each 1,536 numbers long.

> **💡 Think! Where do 1,536 numbers come from?**
>
> Nobody picked it. It's the two layers' channel counts added together: the first middle layer gives 512 numbers per cell and the second gives 1,024, so stacking them gives 512 + 1,024 = 1,536. Those counts were fixed by the network's designers; read other layers, or use another network, and the number changes (DINOv2 in Part 3 gives 384). What matters is *which* layers you read, not the count.

## Idea 3: "weird" becomes "far away"

Once patches are vectors, similar-looking patches land close together, and different-looking ones land far apart.

**Analogy:** think of every patch as a pin on a map. Pins from good bottles cluster into dense neighborhoods: "rim", "glass wall", "background". A patch from a chipped rim lands in empty desert, far from every neighborhood. *How weird is this patch?* turns into *how far is it from the nearest normal pin?*, which is a simple geometry question.

![A defect patch lands far from every cluster of normal patches](../assets/diagrams/feature-map.svg)

Two distance measures you'll see:

- **Euclidean distance:** the straight-line distance between two vectors.
- **Cosine distance:** 1 minus the cosine of the angle between them. It ignores the vectors' lengths and only compares their directions.

## A newer kind of borrowed eyes: DINOv2

Since about 2024, the strongest methods use **self-supervised foundation models** such as **DINOv2**. DINOv2 was trained on 142 million images *without any labels*, so its patch descriptions aren't biased toward ImageNet's 1,000 categories. You'll swap it in during Part 3, and the optional Segment 14 explains how it learned without labels.

## Check yourself

1. Why would a single whole-image feature miss a tiny scratch?
2. Why not use the network's last layer?
3. Do we train the feature extractor?

<details>
<summary>Answers</summary>

1. The scratch is a tiny fraction of the image, so it barely changes a whole-image summary.
2. The last layer encodes "what object is this?". A chipped bottle and a good bottle are both "bottle".
3. No. It stays frozen. That's why these methods need no defect labels and very little training.

</details>

---

| [⏮️ Segment 3: Grading a detector](03-grading-a-detector.md) | **Next:** there are many ways to turn "distance from normal" into a detector. [Segment 5: A map of the field ⏭️](05-map-of-the-field.md) |
|:---|---:|
