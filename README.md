# Visual Anomaly Detection from Zero

**A hands-on, beginner-friendly tutorial: from "what is an anomaly?" to a 2025 model that inspects 15 different products with a single network.**

[![Open Part 2 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-GITHUB-USERNAME/visual-anomaly-detection-tutorial/blob/main/notebooks/part2-patchcore.ipynb)
[![Code: MIT](https://img.shields.io/badge/code-MIT-blue.svg)](LICENSE)
[![Content: CC BY-NC-SA 4.0](https://img.shields.io/badge/content-CC%20BY--NC--SA%204.0-lightgrey.svg)](LICENSE-CONTENT.md)

![Tutorial journey map: three parts, from the anomaly detection problem to a unified Dinomaly model](assets/diagrams/journey-map.svg)

## Who this is for

You know the basics of machine learning: what a neural network is, what a pretrained model is, and what a train/test split is. You have **never** worked on anomaly detection. By the end you will know the main ideas, the standard tools and metrics, and how a recent method works from the inside, because you will have built it yourself.

## What you will build

| Part | You build | Real result from the author's run |
| --- | --- | --- |
| 1. The problem and the ideas | A mental model of the field. No code | — |
| 2. A classic detector | PatchCore, first with a library and then from scratch | Bottle: image AUROC **1.000**, pixel AUROC **0.984**, AUPRO **0.931** |
| 3. Modern techniques | Dinomaly (CVPR 2025): one model for all 15 MVTec AD products | *Recorded outputs coming soon; the notebook is ready to run* |

## How each segment works

Every segment is about a **5-minute read** and follows the same pattern:

1. **The idea:** the concept in plain English, usually with an everyday analogy and a diagram.
2. **Build it:** code you run yourself. Every line has a comment saying what it does and the shape of the tensor it produces, written like `[8, 1536, 28, 28]`.
3. **✅ Sanity tests:** after each function, a tiny example where the right answer is known (for example, "a perfect heatmap scores 1.0", or "the coreset keeps the one rare point"). They check your code and double as running examples.
4. **Check yourself:** what you should see, and what it means if you don't.

Along the way you will also find:

- **💡 Think!** boxes: curiosity-provoking questions that connect ideas to practical cases.
- **Your run** figures: real outputs from an executed notebook, so you can compare your results with a known-good run.
- **A recap storyboard** at the end of each part, summarising it on one page.

## Roadmap

| # | Segment | Read | Where |
| --- | --- | --- | --- |
| **Part 1** | **The problem and the ideas** *(concepts only)* | | |
| 1 | The inspector's problem | 5 min | [Read](part1-foundations/01-the-inspectors-problem.md) |
| 2 | Learn normal, score surprise | 5 min | [Read](part1-foundations/02-learn-normal-score-surprise.md) |
| 3 | Grading a detector: AUROC, AUPRO, F1-max | 5 min | [Read](part1-foundations/03-grading-a-detector.md) |
| 4 | Describing each patch: pretrained features | 5 min | [Read](part1-foundations/04-describing-each-patch.md) |
| 5 | A map of the field | 5 min | [Read](part1-foundations/05-map-of-the-field.md) |
| **Part 2** | **Build a classic detector: PatchCore** *(hands-on)* | | [Notebook](notebooks/part2-patchcore.ipynb) |
| 6 | Meet the data: MVTec AD | 5 min | Part 2 notebook |
| 7 | Tensor toolkit primer | 5 min | Part 2 notebook |
| 8 | Your first detector in 10 lines | 5 min | Part 2 notebook |
| 9 | Opening the box: patch features | 5 min | Part 2 notebook |
| 10 | Memory bank and coreset | 5 min | Part 2 notebook |
| 11 | From distances to heatmaps | 5 min | Part 2 notebook |
| 12 | Grading your own detector | 5 min | Part 2 notebook |
| Lab | Fixed size or target distance? A coreset experiment | 10 min | Part 2 notebook |
| **Part 3** | **Modern techniques: Dinomaly** *(hands-on, GPU)* | | [Notebook](notebooks/part3-dinomaly.ipynb) |
| 13 | Better eyes: DINOv2 features | 5 min | Part 3 notebook |
| 14 | *Optional:* how DINOv2 learned without labels | 5 min | [Read](part3-modern/14-how-dinov2-learned.md) |
| 15 | Dinomaly, the idea | 5 min | Part 3 notebook |
| 16 | Dinomaly, the build | 5 min | Part 3 notebook |
| 17 | Dinomaly, training and scoring | 5 min | Part 3 notebook |
| 18 | Capstone: one model for 15 products | 5 min | Part 3 notebook |
| 19 | Capstone: judge, debug, tune | 5 min | Part 3 notebook |
| 20 | Where to go next | 5 min | Part 3 notebook |
| | **FAQ and troubleshooting** | | [Read](faq.md) |

## Quick start

1. Read Part 1. It needs nothing but a browser.
2. Open the Part 2 notebook in Colab with the badge at the top of this page.
3. In Colab, choose **Runtime → Change runtime type → T4 GPU**, then run the cells from top to bottom while reading along.

The first run downloads the MVTec AD dataset (about 5 GB, roughly 2 minutes on Colab).

## Requirements

Everything runs on a **free Google Colab T4 GPU**. Part 2 also runs on a CPU, just slowly. The versions below are the ones the published outputs were produced with:

| Package | Version |
| --- | --- |
| Python | 3.13 (Colab default) |
| PyTorch | 2.14.1 (CUDA 13, Colab default) |
| Anomalib | 2.9.1 |
| timm | 1.0.32 |
| Lightning | 2.6.6 |
| scikit-learn / scikit-image | 1.10.0 / 0.26.0 |

To reproduce locally: `pip install -r requirements.txt`. Install PyTorch first if your machine doesn't already have it (see [pytorch.org](https://pytorch.org/get-started/locally/)).

## What's in this repository

```
visual-anomaly-detection-tutorial/
├── README.md                this page
├── part1-foundations/       Segments 1–5 (reading only)
├── notebooks/               Part 2 (with recorded outputs) and Part 3 notebooks
├── part3-modern/            Segment 14, the optional DINOv2 deep dive
├── faq.md                   reader questions and troubleshooting
├── assets/diagrams/         every diagram as SVG (png/ holds copies used in the notebooks)
├── assets/infographics/     recap storyboards
├── assets/figures/          selected figures from the recorded run
├── tools/                   scripts that build the diagrams and notebooks
├── website/                 optional: settings to publish this as a website
├── requirements.txt         pinned versions
├── LICENSE                  MIT, for the code
└── LICENSE-CONTENT.md       CC BY-NC-SA 4.0, for the text and figures
```

## The dataset, and why the licence matters

This tutorial uses the **MVTec AD** dataset by MVTec Software GmbH. It is licensed **CC BY-NC-SA 4.0: non-commercial use only**.

- The dataset is **not** included in this repository. The notebooks download it from the official source.
- Some notebook outputs show MVTec AD images. For that reason the tutorial's text and figures share the same licence (see [LICENSE-CONTENT.md](LICENSE-CONTENT.md)).
- For commercial work, the same code runs on **VisA** (CC BY 4.0).

If you use MVTec AD, please cite: Bergmann, Fauser, Sattlegger and Steger, *MVTec AD: A Comprehensive Real-World Dataset for Unsupervised Anomaly Detection*, CVPR 2019.

## Questions?

Ask in [Discussions](https://github.com/YOUR-GITHUB-USERNAME/visual-anomaly-detection-tutorial/discussions). Good questions become new entries in the [FAQ](faq.md).

## Credits

Written by **Karthik Iyer**.

The methods taught here come from these papers and projects:

- Roth et al., [Towards Total Recall in Industrial Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2022/html/Roth_Towards_Total_Recall_in_Industrial_Anomaly_Detection_CVPR_2022_paper.html) (PatchCore), CVPR 2022
- Guo et al., [Dinomaly: The Less Is More Philosophy in Multi-Class Unsupervised Anomaly Detection](https://arxiv.org/abs/2405.14325), CVPR 2025
- Oquab et al., [DINOv2: Learning Robust Visual Features without Supervision](https://arxiv.org/abs/2304.07193), 2023
- [Anomalib](https://github.com/open-edge-platform/anomalib), the open-source anomaly detection library by Intel's Open Edge Platform team

## Licence

- **Code** (code cells in the notebooks, any `.py` files): [MIT](LICENSE).
- **Text and figures** (Markdown pages, notebook text cells, diagrams, output figures): [CC BY-NC-SA 4.0](LICENSE-CONTENT.md).
