# Cross-Attention Graph Neural Networks for Protein–Ligand Binding Affinity Prediction

![t-SNE Analysis](results/tsne.png)

---

## 📌 Project Overview

This repository contains the implementation of a **Cross-Attention Graph Neural Network (CA-GNN)** for **protein–ligand binding affinity prediction**. The model integrates:

- **Ligand molecular graphs** (via Graph Attention Networks, GAT)  
- **Protein embeddings** (via ESM-2 protein language model)  
- **Bidirectional multi-head cross-attention** to explicitly model protein–ligand interactions  

The goal is to accurately predict binding free energies (ΔG, kcal/mol) and their standardized pKd equivalents. This work advances drug discovery pipelines by moving beyond docking-based scoring functions toward **interpretable, data-driven binding affinity prediction**.

---

## 🚀 Why This Matters

Predicting protein–ligand binding affinity is **central to drug discovery**, but classical approaches such as docking or empirical scoring often fail to generalize across diverse targets. By combining **graph neural networks** for ligands with **protein language models** for proteins, we capture both chemical structure and evolutionary/structural context. The **cross-attention mechanism** allows ligands and proteins to selectively attend to one another, mimicking the biochemical reality of binding.

**Key novelties:**
- **Bidirectional cross-attention**: explicit atom–residue interaction modeling.
- **Integration of ESM-2 embeddings**: large-scale pretrained protein language model knowledge.
- **Comprehensive diagnostics**: calibration curves, error vs affinity, PCA/t-SNE latent space analysis.

---

## 🏗️ Model Architecture

The CA-GNN has four main components:

1. **Ligand Encoder (GNN):**  
   - 3 Graph Attention Network (GAT) layers  
   - 4 attention heads per layer  
   - Input: 8 atom features + 4 bond features → Output: 128-dim embeddings  

2. **Protein Encoder (ESM-2 Compression):**  
   - ESM-2 embeddings (320-dim per residue)  
   - Learnable multi-head attention compressor → 16 protein tokens of 128-dim  

3. **Cross-Attention Module:**  
   - Bidirectional multi-head attention  
   - Ligand atoms attend to protein tokens, and proteins attend to ligands  

4. **Fusion Head (Prediction MLP):**  
   - Concatenates ligand + protein attended features  
   - 3-layer MLP → scalar prediction of binding affinity (pKd / ΔG)  

**Total Parameters:** ~318k (trainable)  
**Optimizer:** AdamW (lr=1e-3, weight decay=1e-5)  
**Loss:** Mean Squared Error (MSE) on pKd scale  

---

## 📊 Dataset

- **Source:** ChEMBL + BindingDB  
- **Size:** 73,575 protein–ligand pairs  
- **Proteins:** 2,259 unique sequences  
- **Range:**  
  - pKd: 2.1 – 14.8  
  - ΔG: -20.2 to -2.9 kcal/mol  
- **Split:** Train 70% / Validation 10% / Test 20%  

The dataset is skewed toward mid-range affinities (-12 to -6 kcal/mol), reflecting experimental availability.

---

## 📈 Results

### Performance (ΔG scale, kcal/mol)
| Split       | R²    | MAE   | RMSE  |
|-------------|-------|-------|-------|
| Train       | 0.448 | 1.275 | 1.673 |
| Validation  | 0.423 | 1.313 | 1.713 |
| Test        | 0.448 | 1.285 | 1.686 |

- **Chemical Accuracy:**  
  - ±1.0 kcal/mol → 48% of predictions  
  - ±2.0 kcal/mol → 80% of predictions  

![Prediction Scatter](results/scatter.png)
*True vs Predicted ΔG with regression-to-the-mean at extremes.*

---

## 🔍 Diagnostics

### Calibration
- Strong binders underpredicted (+2.3 kcal/mol mean error)  
- Weak binders overpredicted (-2.2 kcal/mol mean error)  
- Driven by **data imbalance** and **heteroscedastic label noise**

### Latent Space
- PCA/t-SNE show a **continuous affinity manifold**, not discrete clusters  
- Errors are globally distributed (not localized to specific sub-domains)  

![Latent Space](results/latent.png)
*PCA visualization of ligand–protein fusion space.*

---

## ⚠️ Limitations & Future Work

- **Representation:** Current model uses 2D ligand graphs only; adding 3D conformational or docking-derived features may improve accuracy.  
- **Uncertainty Quantification:** Predictions are point estimates; incorporating variance outputs (heteroscedastic loss, Bayesian NNs) would make results more reliable.  
- **Interpretability:** Attention weights can be analyzed to highlight residue–atom interactions.  
- **Data Balance:** Calibration bias can be mitigated with stratified sampling or reweighting.  

---

## 📦 Repository Structure
├── data/ # ChEMBL + BindingDB processed dataset
├── models/ # CA-GNN architecture
├── training/ # Training scripts and loops
├── results/ # Metrics, plots, and checkpoints
└── README.md # Project documentation


---


## 🙏 Acknowledgments

We thank the developers of **ChEMBL**, **BindingDB**, and **ESM-2** for providing open access to high-quality datasets and pretrained models.

---

# License
This project is protected under the terms impose on its license.
See the [LICENSE](LICENSE) file for more details.

![License](https://img.shields.io/badge/license-Custom-lightgrey.svg)

---

## 📬 Citation

If you use this repository, please cite:

**Bruno Cucco.** *Cross-Attention Graph Neural Networks for Protein–Ligand Binding Affinity Prediction*. University of Texas at Austin, 2025.

