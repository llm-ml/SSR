# SSR: Structured Spectral Reasoning for Frequency-Adaptive Multimodal Recommendation

- *Structured Spectral Reasoning for Frequency-Adaptive Multimodal Recommendation*

---

## Overview

Multimodal recommendation integrates collaborative signals with heterogeneous item content such as images and text, yet it remains challenged by modality-specific noise, semantic inconsistency, and unstable propagation over user–item graphs. These issues are often amplified by naive fusion or shallow modeling, leading to weakened generalization and poor robustness. While recent studies have explored the frequency domain as a lens to separate stable semantics from noisy components, most existing approaches rely on static filtering or reweighting, and lack the ability to reason over spectral structure or adapt to modality-specific reliability. To address these challenges, we propose Structured Spectral Reasoning (SSR), a frequency-aware multimodal recommendation framework built around a four-stage spectral pipeline that decomposes graph-based multimodal signals into spectral bands via graph-guided spectral transformations to expose semantic granularity, modulates band-level reliability with spectral band masking as a training-time masking strategy paired with a prediction-consistency objective to suppress brittle frequency components, fuses complementary frequency cues through hyperspectral reasoning with lightweight low-rank cross-band interactions, and aligns modality-specific spectral features via contrastive spectral regularization to promote semantic and structural consistency across modalities.

---

## Installation

We provide two options to set up the conda environment.

### Option A: Install from `environment.yaml` (recommended)

```bash
conda env create -f environment.yaml
conda activate mmrec
```

### Option B: Install from `environment.txt` (explicit spec)

```bash
conda create -n mmrec --file environment.txt
conda activate mmrec
```

> If your environment name is different, replace `mmrec` with your own env name.

---

## Data

Our datasets follow the same format as **MMRec**.  
Please download the datasets and place them under the `data/` directory, then you can run experiments directly.

```text
SSR/
├── data/
│   ├── dataset_name_1/
│   ├── dataset_name_2/
│   └── dataset_name_3/
├── src/
└── run_exp.sh
```

---

## Running

Run the following script to start training and evaluation:

```bash
sh run_exp.sh
```

---

## Notes and Suggestions

## Notes and Suggestions

- Considering big and sparse graphs can get numerically messy, we mostly use a rule-based Chebyshev approximation for the graph spectral transform. For smaller user/item graphs, we also provide a full decomposition reference implementation. The key point is **if the spectral decomposition or rescaling is even a bit off, performance can drop fast.**

- In practice, directly learning Chebyshev coefficients often doesn’t converge stably. It can also lead to weird behaviors like overfitting or energy being pushed into the wrong frequency bands, which hurts recommendation metrics. That’s why the current default is a hand-set (rule-based) filter that’s much more stable.

- Different datasets have very different graph structure and noise level. So Chebyshev filter settings, and related stuff like spectral rescale range, number of bands, polynomial order K, usually need dataset-level tuning. A setup that works great on dataset A may not be optimal on dataset B.

- Frequency-domain components are a strong inductive bias and they’re sensitive to implementation details. It’s common that to try a bunch of hyperparameter combinations to hit the best score. If don’t do careful tuning, results may be ~0.2%–0.3% lower, sometimes more, depending on transform error and training stability.

- If you can construct a stable and transferable spectral transform, please feel free to contact us, we’d love to hear about it. If you can implement a Chebyshev-based transform that’s stable across datasets, reproducible, and gives consistent gains, please feel free to contact us. We will be very greatful on that. We’re happy to discuss and we’d consider incorporating a more general learnable spectral transform in future versions.

- In our experiments, **User Graph** representation learning provides a stable improvement of about **0.1%–0.2%**.
- If a dataset does **not** provide user embeddings, you can still run SSR directly. Our code is compatible with this setting, and the reproduction gap should still remain within **0.3%** even without the user-graph component.
- For user embeddings, you may construct them using:
  - user profiles (if available),
  - aggregation of multimodal embeddings of interacted items in the training set,
  - embeddings learned from raw item data of the interacted items in the training set.
  This part typically yields an additional **0.1%–0.3%** improvement.

If your reproduction gap exceeds **0.3%** after a carefully hyper-parameter fine-tuning, or you encounter any issues, **please feel free to contact us** at: **weiyangvia@gmail.com, chenyiqun990321@ruc.edu.cn**.  
If there is no response after one week, please contact the authors in reverse order as listed in the paper.

**For any questions or discussions, please contact us first. Thanks for your understanding and interest!**

---

## Citation

If you find this work helpful, please consider citing our paper:

```bibtex
@article{yang2025structured,
  title={Structured Spectral Reasoning for Frequency-Adaptive Multimodal Recommendation},
  author={Yang, Wei and Zhong, Rui and Chen, Yiqun and Lu, Chi and Jiang, Peng},
  journal={arXiv preprint arXiv:2512.01372},
  year={2025}
}
```

In addition, our implementation is built upon **MMRec**. Please also cite:

```bibtex
@inproceedings{zhou2023mmrec,
  title={Mmrec: Simplifying multimodal recommendation},
  author={Zhou, Xin},
  booktitle={Proceedings of the 5th ACM International Conference on Multimedia in Asia Workshops},
  pages={1--2},
  year={2023}
}
```
