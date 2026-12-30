# DSGait

**DSGait: Dynamic–Static Feature Fusion with Cross-Branch Local Reassembly for Silhouette-Based Gait Recognition**

> **Release status:** Project overview only; source code and weights are not publicly available yet.

## Overview

DSGait integrates dynamic motion cues and static shape information from the same silhouette sequence. A Pseudo-3D backbone extracts temporal motion features, while a lightweight gait energy image (GEI) branch represents average silhouette structure. Cross-Branch Local Reassembly (CBLR) links the two feature streams before element-wise fusion. The fused features are transformed into part-based gait embeddings for identity retrieval.

## Overall architecture

![Overall architecture of DSGait](assets/overall_architecture.png)

## Key components

### Dynamic branch (Pseudo-3D backbone)

The dynamic branch uses spatial and temporal convolutions to extract motion-related features. Temporal max pooling produces a 512 × 16 × 11 feature map from a single silhouette sequence of shape 1 × T × 64 × 44.

![Dynamic branch](assets/dynamic_branch.png)

### Static branch (GEI-Net)

Temporal averaging produces a GEI, which is encoded by a lightweight convolutional branch. Bilinear interpolation aligns its spatial dimensions with the dynamic feature map.

![Static branch](assets/static_branch.png)

### Cross-Branch Local Reassembly (CBLR)

CBLR jointly uses information from both branches to compute local reassembly kernels. A 5 × 5 neighborhood is used to aggregate static features, while a 3 × 3 neighborhood estimates a local reference for the dynamic feature. The difference between the dynamic feature and its reference is added back to the original dynamic feature. The enhanced dynamic feature and the reassembled static feature are then summed element-wise.

![Cross-Branch Local Reassembly](assets/cblr.png)

### Part-based representation

Horizontal pooling over 16 regions and separate linear projections produce a 256 × 16 gait embedding. Training combines triplet loss and identity classification; retrieval uses the part-based embedding.

![Representation learning and training supervision](assets/representation_head.png)

## Benchmark results

The following values are reported in the current manuscript (%, higher is better).

### Gait3D

| Method | Rank-1 | Rank-5 | Rank-10 | mAP | mINP |
|:--|--:|--:|--:|--:|--:|
| TrackletGait | 70.40 | 85.90 | 88.10 | 62.05 | 42.81 |
| DSGait | 70.70 | 86.00 | 89.20 | 62.97 | 43.48 |


### CASIA-B

| Condition | Rank-1 | Rank-5 | Rank-10 | mAP | mINP |
|:--|--:|--:|--:|--:|--:|
| Normal walking (NM) | 92.47 | 97.07 | 98.53 | 92.71 | 90.53 |
| Bag carrying (BG) | 87.18 | 94.23 | 96.80 | 87.70 | 84.40 |
| Clothing change (CL) | 74.81 | 88.02 | 93.21 | 77.08 | 72.91 |
| Mean | 84.82 | 93.11 | 96.18 | 85.83 | 82.62 |


The clothing-change condition shows the largest improvement over TrackletGait on CASIA-B. The overall average Rank-1 results of the two methods are close.

## Datasets

Please obtain the datasets from their respective providers and follow their access and use terms. No raw gait videos, silhouette sequences, or checkpoints are redistributed in this project page.

- [Gait3D benchmark](https://github.com/Gait3D/Gait3D-Benchmark): unconstrained gait recognition.
- [CASIA Gait Database](http://www.cbsr.ia.ac.cn/english/Gait%20Databases.asp): controlled multi-view gait recognition.

## Code availability

The training and evaluation code, documentation, and model weights are planned for release upon acceptance of the manuscript, subject to author approval, verification of redistribution rights, and reproducibility checks. They are not available for download at this time.

## Acknowledgments

The implementation draws on [OpenGait](https://github.com/ShiqiYu/OpenGait) and the principles of [FreqFusion](https://github.com/Linwei-Chen/FreqFusion) and CARAFE. We thank the authors of the referenced methods and the dataset providers.
