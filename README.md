# Enhancing Cancer Drug Response Prediction with Graph Neural Networks and Multi-Scale Knowledge Distillation

[![Paper](https://img.shields.io/badge/Paper-BMC%20Bioinformatics-blue)](https://doi.org/10.1186/s12859-025-XXXXX)  
[![Dataset](https://img.shields.io/badge/Dataset-GDSC%20%7C%20CCLE-green)](https://www.cancerrxgene.org/)  
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)  

**Authors:**  
Dhekra Saeed, Huanlai Xing, and Li Feng  
School of Computing and Artificial Intelligence, Southwest Jiaotong University, Chengdu, China  

---

## 📖 Introduction

Cancer drug response prediction (CDRP) is a key challenge in **precision medicine**.  
We propose **Multi-Scale Graph Knowledge Distillation (MsGKD)** — a novel framework that:  

- Distills knowledge from **multiple teacher GNNs of varying depths**.  
- Builds a **compact student GNN model** that captures both local and global topological semantics.  
- Achieves **state-of-the-art performance** while being efficient on **resource-constrained devices** (Raspberry Pi, Jetson Nano).  

---

## 🚀 Key Features
- **Multi-Scale Knowledge Distillation (MsGKD):** Student learns from multi-depth teacher GNNs.  
- **Efficiency:** Up to **70% faster runtime** and **81% less memory** usage than teacher models.  
- **Accuracy:** Outperforms state-of-the-art methods like tCNNS, GCN, ARMA, ChebNet, GraphDRP, GraTransDRP, and GraOmicDRP.  
- **Generalizability:** Works well on **GDSC** and **CCLE** datasets, including **unseen drugs** and **new cell lines**.  

---

## 📊 Results on Benchmark Datasets

| Dataset | Test Type | Metric | Best Baseline | **Ours (MsGKD)** |
|---------|-----------|--------|---------------|------------------|
| **GDSC (Mixed Test)** | PCC | 0.9300 (GraphDRP, GraTransDRP) | **0.9390** |
|                         | RMSE | 0.0244 | **0.0221** |
| **CCLE (Mixed Test)**  | PCC | 0.7858 (GCN) | **0.7878** |
|                         | RMSE | 0.0508 (GCN) | **0.0481** |
| **GDSC (Unseen Cell Lines)** | PCC | 0.8405 (GraTransDRP) | **0.8536** |
| **CCLE (Unseen Cell Lines)** | PCC | 0.7292 (GraphDRP) | **0.7332** |

✅ Demonstrated **state-of-the-art predictive performance** with reduced runtime and memory usage.  

---

## ⚙️ Installation

This repo is implemented in **PyTorch** and **PyTorch Geometric**.  

```bash
# Create conda environment
conda create -n msgkd python=3.8 -y
conda activate msgkd

# Install PyTorch (adjust CUDA version if needed)
pip install torch==1.11.0 torchvision==0.12.0 torchaudio==0.11.0

# Install PyTorch Geometric (with CUDA 11.3 wheels)
pip install torch-scatter torch-sparse torch-geometric -f https://data.pyg.org/whl/torch-1.11.0+cu113.html

# Other dependencies
pip install matplotlib tensorboardX
```

---

## 📂 Dataset Preparation

We used two benchmark datasets:

1. **[Genomics of Drug Sensitivity in Cancer (GDSC)](https://www.cancerrxgene.org/)**  
   - IC50 values for ~250 drugs across 1000+ cancer cell lines.  

2. **[Cancer Cell Line Encyclopedia (CCLE)](https://portals.broadinstitute.org/ccle)**  
   - Genomic and pharmacogenomic profiles of cell lines.  

Data preprocessing scripts are provided in `data/`.  

---

## 🏃 Usage

### Training
```bash
python tools/train.py configs/msgkd/msgkd_config.py
```

### Testing
```bash
python tools/test.py configs/msgkd/msgkd_config.py saved_models/best_model.pth
```

---

## 📦 Repository Structure

```
|--- data/               # Processed datasets (GDSC, CCLE)
|--- configs/            # Model & training configs
|--- models/             # GNN architectures (GCN, GAT, MsGKD)
|--- tools/              # Training and testing scripts
|--- saved_models/       # Pretrained models
|--- results/            # Evaluation outputs
|--- README.md
|--- meta.yml            # Metadata for Papers With Code
```

---

## 🔬 Citation

If you use this work, please cite our paper:

```bibtex
@article{saeed2025msgkd,
  title={Enhancing Cancer Drug Response Prediction with Graph Neural Networks and Multi-Scale Knowledge Distillation},
  author={Saeed, Dhekra and Xing, Huanlai and Feng, Li},
  journal={BMC Bioinformatics},
  year={2025}
}
```

---

## 📜 License
This project is licensed under the **MIT License**.  

---

## 📌 Links
- 📄 Paper (BMC Bioinformatics): [DOI link](https://doi.org/10.1186/s12859-025-XXXXX) *(update once available)*  
- 📦 Dataset: [GDSC](https://www.cancerrxgene.org/), [CCLE](https://portals.broadinstitute.org/ccle)  
- 🏆 Leaderboard: [Papers With Code](https://paperswithcode.com/) *(link will appear once indexed)*  

---
