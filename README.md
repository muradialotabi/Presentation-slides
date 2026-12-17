
<div align="center">

# Privacy-Preserving Misbehavior Detection in Vehicular Ad Hoc Networks Using Horizontal Federated Learning

### An Empirical Ablation Study of Data Heterogeneity, Aggregation Strategies, and Client Dropout

[![Journal](https://img.shields.io/badge/Journal-MDPI%20AI-blue)](https://www.mdpi.com/2673-2688/7/12/538)
[![Paper](https://img.shields.io/badge/Paper-Open%20Access-green)](https://www.mdpi.com/2673-2688/7/12/538)
[![Dataset](https://img.shields.io/badge/Dataset-VeReMi-orange)](#-methodology-at-a-glance)
[![Topic](https://img.shields.io/badge/Topic-Federated%20Learning-purple)](#-methodology-at-a-glance)

<p>
  <a href="#-paper-details">Paper</a> •
  <a href="#abstract">Abstract</a> •
  <a href="#-methodology-at-a-glance">Methodology</a> •
  <a href="#-key-findings">Findings</a> •
  <a href="#-repository-contents">Contents</a> •
  <a href="#-citation">Citation</a> •
  <a href="#-contact">Contact</a>
</p>

</div>

This repository contains the **research poster** and **PowerPoint presentation slides (PPT)** accompanying our paper published in *AI* (MDPI).

---

## 🔗 Quick Links

| | |
| :--- | :--- |
| 📄 **Paper (MDPI)** | [mdpi.com/2673-2688/7/12/538](https://www.mdpi.com/2673-2688/7/12/538) |
| 🖼️ **Poster (PDF)** | [Open Poster](./Poster%20Federated%20Misbehavior%20Detection%20in%20VANETs.pdf) |
| 🎞️ **Slides (PDF)** | [Open Slides](./VANET_FL_Presentation_Floral_Template.pdf) |
| 📥 **Slides (PPTX)** | [Download PPTX](./VANET_FL_Presentation_Floral_Template%20%281%29.pptx) |
| 💻 **Repository** | [muradialotabi/Presentation-slides](https://github.com/muradialotabi/Presentation-slides) |

---

## 🧭 Navigation
- [📄 Paper Details](#-paper-details)
- [📝 Abstract](#abstract)
- [🔬 Methodology at a Glance](#-methodology-at-a-glance)
- [📊 Key Findings](#-key-findings)
- [📁 Repository Contents](#-repository-contents)
- [📚 Citation](#-citation)
- [📬 Contact](#-contact)

---

## 📄 Paper Details
- **Title:** Privacy-Preserving Misbehavior Detection in Vehicular Ad Hoc Networks Using Horizontal Federated Learning: An Empirical Ablation Study of Data Heterogeneity, Aggregation Strategies, and Client Dropout
- **Authors:** Muradi Al-Otaibi <sup>1,*</sup> and Muhamad Felemban <sup>1,2,3</sup>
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

## 🔬 Methodology at a Glance

| Component | Setting |
| :--- | :--- |
| **Dataset** | VeReMi (multiclass misbehavior classification) |
| **Model** | Multilayer Perceptron (MLP) |
| **Learning paradigms** | Centralized Learning (CL), Flat FL, Hierarchical FL |
| **Aggregation** | FedAvg, FedProx (𝜇 = 0.01) |
| **Data partitions** | IID and quantity-skew non-IID |
| **Number of clients** | 5 – 20 |
| **Client dropout** | 10% – 40% (with 20 clients) |
| **Seeds** | 2 |

---

## 📊 Key Findings

- ✅ **IID data:** all methods reached accuracy = **1.0000**.
- 🏆 **Non-IID data:** Centralized Learning performed best in every setting.
- 🥇 **Best federated method:** Flat FedAvg, trailing CL by **0.83–2.54 pp** in accuracy and **4.8–7.4 pp** in Macro-F1.
- ⚖️ **FedAvg vs. FedProx:** FedAvg outperformed FedProx in every quantity-skew setting.
- 🌐 **Hierarchical aggregation:** no accuracy gain in most settings, and higher communication cost (e.g., **5.19 → 20.76 MB** for FedAvg with 15 clients).
- 🛡️ **Client dropout:** accuracy remained stable (change ≤ **0.14 pp**).
- 📌 **Takeaway:** no federated configuration closed the gap to CL under non-IID data; Flat FedAvg offered the best trade-off in most remaining settings.

---

## 📁 Repository Contents

| Resource | Description | Link |
| :--- | :--- | :--- |
| **Research Poster** | Visual summary of the federated learning ablation study, data heterogeneity, aggregation strategies, and dropout analysis | [View Poster (PDF)](./Poster%20Federated%20Misbehavior%20Detection%20in%20VANETs.pdf) |
| **Presentation Slides (PDF)** | Slide deck covering the motivation, methodology, experimental setup, and key findings | [View Slides (PDF)](./VANET_FL_Presentation_Floral_Template.pdf) |
| **Presentation Slides (PPTX)** | Editable PowerPoint version of the slides | [Download Slides (PPTX)](./VANET_FL_Presentation_Floral_Template%20%281%29.pptx) |

---

## 📚 Citation
If you find this work useful, please cite our paper:

```bibtex
@article{alotaibi2026privacy,
  author         = {Al-Otaibi, Muradi and Felemban, Muhamad},
  title          = {Privacy-Preserving Misbehavior Detection in Vehicular Ad Hoc Networks Using Horizontal Federated Learning: An Empirical Ablation Study of Data Heterogeneity, Aggregation Strategies, and Client Dropout},
  journal        = {AI},
  volume         = {7},
  number         = {12},
  article-number = {538},
  year           = {2026},
  publisher      = {MDPI},
  url            = {https://www.mdpi.com/2673-2688/7/12/538}
}
```

---

## 📬 Contact
For questions or collaboration, please open an issue in this repository or contact the authors through the [paper page on MDPI](https://www.mdpi.com/2673-2688/7/12/538).
