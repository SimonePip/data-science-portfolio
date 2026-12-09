# SegFormer with Criss-Cross Attention

Collaborative Advanced Machine Learning coursework, MSc in Data Science, Sapienza University of Rome (2022–2023).

## Objective

Investigate an alternative spatial attention mechanism for semantic segmentation by adapting a pretrained SegFormer-B0 architecture to incorporate Criss-Cross Attention (CCA). The project focuses on architectural modification and selective fine-tuning on ADE20K (SceneParse150, 150 semantic classes).

## Contributions and provenance

Simone Piperno worked on the integration of CCA into the SegFormer encoder; Riccardo Agabiti worked on reducing the model to fit the available computing resources (contribution breakdown supplied by Simone). The training notebook contains a replacement routine targeting eight encoder attention modules with channel sizes 32, 32, 64, 64, 160, 160, 256, and 256. The routine freezes existing parameters, replaces the attention modules and makes the decoder trainable. CCA itself is based on the referenced MMCV implementation, not a novel attention mechanism developed in this project.

Original collaborative repository: [ragabiti/Advanced-Machine-Learning-Final-Project](https://github.com/ragabiti/Advanced-Machine-Learning-Final-Project). The original repository retains the commit history. The notebooks preserve the original executable code and saved results, supplemented with evaluation notebooks recovered from the project archive. The portfolio copy removes external W&B login setup and disables reporting, translates identified Italian comments and sanitizes notebook metadata. Original modeling code and historical metrics are otherwise preserved.

## Historical experiments

| Result | Value |
| --- | ---: |
| First recorded training loss | 3.1511 |
| Last recorded training loss | 2.5109 |
| First recorded validation loss | 2.7274 |
| Last recorded validation loss | 2.4232 |
| Mean of per-image IoU scores, epoch 8 | 0.0994517111 |
| Mean of per-image IoU scores, epoch 16 | 0.0973085657 |
| Validation images evaluated quantitatively | 2,000 |
| Validation images used in qualitative comparison | 100 |

The IoU figures are averages of per-image mean IoU values, not the conventional dataset-level classwise mIoU. According to the author, the per-image evaluation was chosen because of memory constraints in the Drive/Colab workflow. The original protocol is retained. These historical outputs have not been independently reproduced. They do not establish an improvement over the original SegFormer. Model checkpoints through epoch 16 were located in the original project archive but are not included here.

### Learning curves

![Original training and validation loss curves](figures/training-validation-loss.png)

The historical loss curves are recovered directly from the saved output of `grafico_loss.ipynb`. Both losses decrease overall, but this alone does not demonstrate improved segmentation performance.

### Qualitative segmentation results

The archived experiment generated 100 comparisons between the modified model, the pretrained ADE20K reference and ground-truth masks. Four regularly spaced examples were previously recovered; ADE20K-derived comparison images are withheld from this release candidate pending redistribution permission. The comparison notebook is retained for provenance. The two prediction overlays and annotation mask use different color mappings, and qualitative examples do not establish superior accuracy.

## Notebooks

- [Training and architectural integration](notebooks/AML-training.ipynb)
- [Original epoch-8 evaluation](notebooks/MIOU.ipynb)
- [Epoch-16 evaluation](notebooks/MIOU-epoch16.ipynb)
- [Loss curves](notebooks/grafico_loss.ipynb)
- [Qualitative comparison](notebooks/confronto_visivo.ipynb)

Tools: Python, PyTorch, torchvision, Hugging Face Transformers/Datasets/Evaluate, Weights & Biases, NumPy, Matplotlib, seaborn.

## Implementation and evaluation limitations

The archived initialization routine is commented out in the resumed-training notebook; the active path loads an epoch-6 checkpoint. Its attention wrapper reshapes token tensors without a channel-axis permutation, and geometric augmentation is applied to images without synchronizing masks. These historical choices are preserved and may affect segmentation quality. Training creates a fresh Trainer for each epoch, without explicit optimizer/scheduler-state restoration. The evaluation does not establish a matched quantitative pretrained baseline, independent label-convention verification or standard dataset-level mIoU. The saved losses contain 15 paired observations from checkpoint logs; they should not be interpreted as a complete independently verified training history.

## Reproducibility

This is an archived coursework experiment, not a ready-to-run benchmark. The original notebooks depend on historic Kaggle/Colab paths, pretrained checkpoints, and package versions. The original implementation and evaluation protocol are preserved; no methodological changes or retraining have been performed. The training notebook has no saved outputs. The historical evaluation and loss notebooks retain their recorded outputs. Load full-object PyTorch checkpoints only from trusted sources.

## References

- Xie et al., *SegFormer: Simple and Efficient Design for Semantic Segmentation with Transformers*, NeurIPS 2021: https://arxiv.org/abs/2105.15203
- Huang et al., *CCNet: Criss-Cross Attention for Semantic Segmentation*, ICCV 2019: https://arxiv.org/abs/1811.11721
- MMCV CCA implementation (referenced in the original notebook): https://mmcv.readthedocs.io/en/latest/_modules/mmcv/ops/cc_attention.html
- Hugging Face SegFormer source (v4.25.1): https://github.com/huggingface/transformers/blob/v4.25.1/src/transformers/models/segformer/modeling_segformer.py

Private portfolio staging only: the original repository has no declared license. Confirm collaborator permission, applicable third-party code license/notice requirements, and permission to redistribute ADE20K-derived images before public redistribution.
