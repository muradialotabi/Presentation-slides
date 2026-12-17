# Privacy-Preserving Misbehavior Detection in Vehicular Ad Hoc Networks Using Horizontal Federated Learning: An Empirical Ablation Study of Data Heterogeneity, Aggregation Strategies, and Client Dropout

[![Journal](https://img.shields.io/badge/Journal-MDPI%20AI-blue)](https://www.mdpi.com/2673-2688/7/12/538)
[![Paper](https://img.shields.io/badge/Paper-Open%20Access-green)](https://www.mdpi.com/2673-2688/7/12/538)

This repository contains the **research poster** and **PowerPoint presentation slides (PPT)** accompanying our paper published in *AI* (MDPI).

---

## 📄 Paper Details
- **Title:** Privacy-Preserving Misbehavior Detection in Vehicular Ad Hoc Networks Using Horizontal Federated Learning: An Empirical Ablation Study of Data Heterogeneity, Aggregation Strategies, and Client Dropout
- **Authors:** Muradi Al-Otaibi 1,* and Muhamad Felemban 1,2,3
- **Journal:** *AI* (MDPI), Vol. 7, Issue 12, 538 (2026)
- **Full Paper:** [Read on MDPI](https://www.mdpi.com/2673-2688/7/12/538)

### Abstract
Vehicular Ad Hoc Networks (VANETs) enable cooperative communication in Intelligent Transportation Systems, but remain exposed to misbehaving nodes. 
This study evaluates Horizontal Federated Learning (HFL) for privacy-preserving misbehavior detection on the VeReMi dataset, 
formulated as multiclass classification. Using a Multilayer Perceptron (MLP), we compare Centralized Learning (CL) with flat and hierarchical Federated Averaging 
(FedAvg) and Federated Proximal (FedProx, 𝜇=0.01) under independent and identically distributed (IID) and quantity-skew non-IID partitions with 5–20 clients, 
and under a client dropout of 10–40% with 20 clients. Results over two seeds show that all methods reached accuracy =1.0000 under IID data, whereas CL performed 
best in all non-IID settings. Flat FedAvg was the strongest federated method under quantity skew, trailing CL by 0.83–2.54 percentage points in accuracy but
by 4.8–7.4 in Macro-F1, and FedAvg outperformed FedProx in every quantity-skew setting. Hierarchical aggregation did not improve accuracy in most settings and 
raised communication costs (e.g., from 5.19 to 20.76 MB for FedAvg with 15 clients). Accuracy remained stable under dropout (changes of at most 0.14 percentage points). 
Overall, no federated configuration closed the gap to CL under non-IID data, while Flat FedAvg offered the best trade-off in most remaining settings.

---

## 📊 Repository Contents

| Resource | Description | Link |
| :--- | :--- | :--- |
| **Research Poster** | Visual summary of the federated learning ablation study, data heterogeneity, aggregation strategies, and dropout analysis | [Download Poster (PDF)](./poster.pdf) |
| **Presentation Slides** | Slide deck covering the motivation, methodology, experimental setup, and key findings | [Download Slides (PPTX)](./presentation.pptx) |

*(Make sure your uploaded files in the repository match the `./poster.pdf` and `./presentation.pptx` filenames above.)*

---

## 📚 Citation
If you find this work useful, please cite our paper:

```bibtex
@article{paper2026,
  author         = {[Authors]},
  title          = {Privacy-Preserving Misbehavior Detection in Vehicular Ad Hoc Networks Using Horizontal Federated Learning: An Empirical Ablation Study of Data Heterogeneity, Aggregation Strategies, and Client Dropout},
  journal        = {AI},
  volume         = {7},
  number         = {12},
  article-number = {538},
  year           = {2026},
  url            = {[https://www.mdpi.com/2673-2688/7/12/538](https://www.mdpi.com/2673-2688/7/12/538)}
}
