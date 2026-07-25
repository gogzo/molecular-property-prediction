# Molecular Property Prediction with Graph Neural Networks

A machine learning project exploring **molecular property prediction** using Graph Neural Networks (GNNs) and traditional cheminformatics techniques. This project investigates how learned graph representations and molecular fingerprints can be combined to improve predictive performance while maintaining model interpretability.

---

## Overview

Molecules can naturally be represented as graphs, where:

* **Nodes** represent atoms.
* **Edges** represent chemical bonds.

Unlike traditional machine learning approaches that rely solely on handcrafted molecular descriptors, Graph Neural Networks learn molecular representations directly from the graph structure.

This project compares a traditional machine learning baseline with a hybrid Graph Neural Network architecture that combines graph embeddings with molecular fingerprints. The focus extends beyond predictive performance to include **generalization, robustness, and explainability**.

---

## Objectives

* Convert molecular structures into graph representations using **RDKit**
* Build a hybrid Graph Neural Network for molecular property prediction
* Compare GNN performance against a Random Forest baseline
* Combine graph embeddings with ECFP molecular fingerprints
* Evaluate model performance using scaffold-aware data splitting
* Interpret model predictions using explainable AI techniques
* Extend the model to multitask molecular property prediction

---

## Model Architecture

The proposed model combines two complementary molecular representations.

### Graph Representation

The molecular graph is processed using:

* GATv2
* TransformerConv
* Global pooling

This branch learns structural information directly from atomic connectivity.

### Molecular Fingerprints

Extended Connectivity Fingerprints (ECFP4) provide binary descriptors that capture important local chemical substructures.

### Hybrid Representation

The learned graph embedding is concatenated with the fingerprint representation before the final prediction layers, allowing the model to leverage both learned structural information and handcrafted chemical descriptors.

---

## Explainability

To better understand model predictions, the project incorporates explainable AI techniques, including:

* Integrated Gradients
* Atom-level attribution
* Molecular saliency visualization

These methods help identify which regions of a molecule contribute most strongly to a prediction.

---

## Evaluation

Models are evaluated using:

* **R² Score**
* **RMSE**
* **MAE**

To better estimate real-world generalization, scaffold-aware train/test splitting is used instead of random splitting, preventing structurally similar molecules from appearing in both training and testing sets.

Additional experiments include:

* Random Forest baseline comparison
* Multi-seed robustness evaluation
* Hybrid representation analysis
* Multi-task learning

---

## Key Findings

* Graph Neural Networks effectively learn structural information directly from molecular graphs.
* ECFP fingerprints provide complementary chemical information that enhances graph-based representations.
* Scaffold-aware evaluation provides a more realistic estimate of model performance than random train/test splitting.
* Explainability techniques improve understanding of model predictions by highlighting chemically relevant regions.
* Combining graph embeddings with molecular fingerprints leads to stronger molecular representations than using either approach alone.

---

## Technologies

* Python
* PyTorch
* PyTorch Geometric
* RDKit
* Scikit-learn
* Captum
* NumPy
* Pandas
* Matplotlib

---

## Repository

The complete implementation is contained in a single Jupyter notebook:

```text
drug-discovery/
├── drug_discovery_project.ipynb
├── README.md
└── LICENSE
```

The notebook includes:

* Data preprocessing
* Molecular graph construction
* Random Forest baseline
* Hybrid Graph Neural Network
* Model training
* Evaluation
* Explainability
* Multi-task learning experiments

---

## Future Work

* Hyperparameter optimization
* Additional benchmark datasets
* Larger-scale molecular property prediction tasks
* Uncertainty estimation
* External validation on unseen datasets
* Improved calibration analysis

---

## Takeaway

This project demonstrates that molecular property prediction benefits from combining learned graph representations with traditional molecular descriptors. Rather than relying solely on increasingly complex neural network architectures, integrating complementary molecular representations and evaluating them with robust experimental protocols provides a more complete understanding of model performance.

---

## Author

**Martina Gogova**
