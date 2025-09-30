# Cross-Attention Graph Neural Networks for Protein–Ligand Binding Affinity Prediction

![t-SNE Analysis](results/tsne.png)

---

## Project Overview

This repository contains results and details about the manuscript "**Cross-Attention Graph Neural Networks with ESM-2 Embeddings for Protein-Ligand Binding Affinity Prediction**" by B. Cucco. The manuscript is in **preparation** phase, therefore the code is not yet publicly available. This repository contains preliminary results and technical details for portfolio showcase.

The model integrates:

- **Ligand molecular graphs**: Via Graph Attention Networks (GAT).  
- **Protein embeddings**: Via ESM-2 protein language model.  
- **Bidirectional multi-head cross-attention**: For explicitly modeling protein–ligand interactions.  

The goal is to predict binding free energies (ΔG, kcal/mol) and their pKd equivalents. This work advances drug discovery workflows by extending beyond docking-based scoring functions and moving towards interpretable and data-driven binding affinity prediction.

---

## Why This Project Matters
The prediction of protein–ligand binding affinities is key to drug discovery. However, classical approaches such as docking or empirical scoring often fail (or suffer) to generalize to unseen cases. By combining cross-attention mechanism, Graph Neural Networks (GNN) for ligands, and the ESM-2 language model for proteins, we develop an architecture capable of capturing both chemical and evolutionary structures (we call it CA-GNN). The cross-attention mechanism enable ligands and proteins to interact with eachother, mimicking the biochemistry of binding. The architecture developed in this project leads to metrics on-par with the state-of-the-art, while being lightweight and trainable on a Macbook M4 laptop.  

---

## Model Architecture
The CA-GNN has four major components:

1. **Ligand Encoder (GNN):**  
   - Consists of 3 Graph Attention Network (GAT) layers. 
   - We add 4 attention heads per layer.  
   - Input: 8 atom features + 4 bond features. 

2. **Protein Encoder (ESM-2 Compression):**  
   - We employ ESM-2 embeddings.  
   - Learnable multi-head attention compressor. 

3. **Cross-Attention:**  
   - Bidirectional multi-head attention, to model protein-ligand interaction.  
   - Cross tokens communicate.

4. **Fusion Head:**  
   - Concatenates ligand + protein attended features.  
   - 3-layer Multi-Layer Perceptron (MLP), leadning to scalar prediction of binding affinity (pKd / ΔG).  

**Total Parameters in the model:** ~318k.  

**Optimizer:** AdamW. 

**Loss:** Mean Squared Error (MSE) on pKd scale. Custom loss functions are also explored.  

---

## Dataset
- **Sources:** ChEMBL + BindingDB.  
- **Size:** Approximately 74k protein–ligand pairs.  
- **Proteins:** Approximately 2300 unique sequences.  
- **Range considered:**  
  - pKd: 2.1 – 14.8  
  - ΔG: -20.2 to -2.9 kcal/mol  
- **Split:** Train 70% / Validation 10% / Test 20%  
- **Alternative:** Density Functional Theory (DFT) and Molecular Dynamics (MD) could be use to extend the dataset.

---

## Results

### Performance (ΔG scale, kcal/mol)
| Split       | R²    | MAE   | RMSE  |
|-------------|-------|-------|-------|
| Train       | 0.46  | 1.27  | 1.67  |
| Validation  | 0.42  | 1.31  | 1.71  |
| Test        | 0.44  | 1.30  | 1.71  |

- **Chemical Accuracy:**  
  - ±1.0 kcal/mol → 48% of predictions  
  - ±2.0 kcal/mol → 80% of predictions  

![Prediction Scatter](results/scatter.png)

---

## A Few Interpretations

### Calibration
- Strong binders (<-8 kcal/mol) are underpredicted (+2.3 kcal/mol mean error).  
- Weak binders (>-6 kcal/mol) are overpredicted (-2.2 kcal/mol mean error).  
- Driven by data imbalance (as experimentally observed) and label noise (measurement errors for weak binders). 

### Latent Space
- PCA/t-SNE shows a continuous affinity manifold. There are no visible islands, pattern flipping, or chemistry/protein pocket.
- Errors are globally distributed and not localized to specific sub-domains.
- Local neighbors in the fusion space share similar affinity.  

![Latent Space](results/latent.png)

---

## Benchmark Performance
| Split               | R²    | MAE    | RMSE  | 
|---------------------|-------|--------|-------|
| This model          | 0.44  |  1.30  | 1.71  |     
| KronRLS             | 0.40  |  ---   | 0.78  |     
| DeepDTA (CNN-Davis) | 0.63  |  ---   | 0.51  |     

## 📦 Repository Structure
```
├── results/ # Folder containing preliminary results.
└── README.md # This file.
```

---


## Acknowledgments

We thank the developers of **ChEMBL** and **BindingDB** for providing open access to high-quality datasets.

---

# License
This project is protected under the terms impose on its license.
See the [LICENSE](LICENSE) file for more details.

![License](https://img.shields.io/badge/license-Custom-lightgrey.svg)

---

## Citation

If you use this repository, please cite:

**Bruno Cucco.** *Cross-Attention Graph Neural Networks for Protein–Ligand Binding Affinity Prediction*. University of Texas at Austin, 2025.

