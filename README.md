# FedFinShield: Trust-Aware Federated Learning for Adversarially Robust Financial Fraud Detection

This repository contains the official implementation of **FedFinShield** (Federated Financial Shield), a privacy-preserving federated framework tailored for cross-institutional risk management. The framework integrates a Causal Invariant Attention mechanism, Topological Prototype Contrastive Loss, and Spectral-Regularized Trust-Aware Aggregation to ensure adversarial robustness, prevent minority-class forgetting, and maintain regulatory compliance.

**Note on Code Availability:** A portion of the foundational source code for FedFinShield has been uploaded to this repository to provide an overview of the core architecture. The complete source code, including all training scripts, advanced defense modules, neuro-symbolic rule extraction pipelines, and detailed preprocessing scripts for graph and tabular data, will be made publicly available upon the official acceptance of our manuscript. For the duration of the peer-review process, the full codebase has been provided to the journal editors and reviewers as part of the submission package to ensure transparency and reproducibility.

## Dataset Information
FedFinShield was rigorously evaluated across five publicly available real-world financial and graph anomaly detection benchmarks. We do not host the raw data in this repository due to size and licensing constraints, but the official sources are listed below. Preprocessing, non-IID client partitioning, and stratified splitting scripts will be included in the final release.

1. **IEEE-CIS Fraud Detection**: Official Kaggle Repository (https://www.kaggle.com/c/ieee-fraud-detection)
2. **YelpChi (Spam Review Detection)**: Official CARE-GNN Repository (https://github.com/YingtongDou/CARE-GNN)
3. **DGraph (Financial Antifraud)**: Official NeurIPS/Kaggle Repository (https://www.kaggle.com/datasets/binuayannick/dgraph)
4. **European Credit Card Fraud**: Official Kaggle Repository (https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
5. **Taiwan Credit Card Default**: Official UCI Machine Learning Repository (https://archive.ics.uci.edu/ml/datasets/default+of+credit+card+clients)

## Reproduction and Setup
Upon public release, this repository will include:

* A `requirements.txt` file for dependency management.
* Step-by-step scripts for data preprocessing, graph feature aggregation (for YelpChi/DGraph), non-IID Dirichlet client partitioning, and federated model training.
* Configuration files matching the hyperparameters and evaluation protocols (including the 1:3 downsampling threshold) reported in the manuscript.

## Citation
If you find this work or the provided code useful for your research, please cite our paper:

```bibtex
@article{al-huthaifi2026fedfinshield,
  title={Trust-Aware Federated Learning with Prototype Contrastive Attention for Adversarially Robust Financial Fraud Detection},
  author={Al-huthaifi, Musaed and Al-huthaifi, Rasha and Jamil, Izaan and Al-Huda, Zaid and Hijazi, Mohd},
  journal={},
  year={2026},
  note={Submitted for publication}
}
