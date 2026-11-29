# AgroVisNet: Lightweight Plant-Disease Classification and the BD-PlantDX Benchmark

Official code, trained models and experiment outputs for the paper:

> **AgroVisNet: A lightweight Convolutional Network and the BD-PlantDX Expert-Validated Benchmark for Radish, Potato and Pointed Gourd Disease Classification**

## Citation

If you use the **dataset**, the **model** or the **code** in this repository, please cite the paper:

```bibtex
@misc{mandal2026agrovisnetlightweightconvolutionalnetwork,
      title={AgroVisNet: A lightweight Convolutional Network and the BD-PlantDX Expert-Validated Benchmark for Radish, Potato and Pointed Gourd Disease Classification}, 
      author={Md. Abdullah Mandal and Saad Ahmed and Md. Khalid Syfullah},
      year={2026},
      eprint={2609.10469},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2609.10469}, 
}
```

To cite the software itself (code, weights and outputs), use the metadata in [`CITATION.cff`](CITATION.cff). GitHub's **"Cite this repository"** button reads it. When the paper and the software are both relevant, cite both.

## Links

| Resource | Location |
|---|---|
| 📄 Paper (arXiv preprint) | <https://arxiv.org/abs/2609.10469> |
| 🗂️ BD-PlantDX dataset (permanent archive) | <https://doi.org/10.5281/zenodo.24473183> |
| 💻 Code, trained weights and outputs | <https://github.com/Abdullah2104/agrovisnet> (this repository) |

## Repository structure

```
root/
├── proposed-custom-model/            # AgroVisNet: training, multi-seed, robustness, cross-dataset
├── sota-models/                      # six ImageNet-pretrained timm baselines
├── ablation/                         # V0–V10 component ablation
├── efficiency/                       # MACs, TFLite export/quantization, desktop + Android latency
├── grad-cam/                         # Grad-CAM / Grad-CAM++, faithfulness, sanity check
├── statistical-significance/         # paired Wilcoxon + t-test with Holm correction
├── dataset/                          # BD-PlantDX split manifests (MD5), data-integrity certificate
├── requrements.txt                    # Python dependencies
├── CITATION.cff                      # citation metadata
├── LICENSE                           # code license
└── README.md                         # this file
```

## License

- **Code:** MIT. See [LICENSE](LICENSE).
- **Dataset (BD-PlantDX images and the manifests in `dataset/`):** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Use of the dataset is restricted to non-commercial research and educational purposes, and the associated paper must be cited. Any commercial use is prohibited.

## Contact

**Md. Abdullah Mandal** (corresponding author), Department of CSE, BAUST: abdullahmandalm@gmail.com

For questions about the code, please open a GitHub issue.
